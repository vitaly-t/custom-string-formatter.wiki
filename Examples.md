Some useful code examples of using `custom-string-formatter`.

* [Function Filter](#function-filter)
* [Date Filter](#date-filter)
* [Replace In File](#replace-in-file)

### Function Filter

To get a value from a function (possibly with parameters), you can implement a filter for that:

```ts
class FuncFilter implements IFilter {
    transform(value: any, args: string[]) {
        const func = value?.[args[0]]; // our function
        if (typeof func === 'function') {
            return func.apply(value, args.slice(1));
        }
        throw new Error(`Filter "func" expected function "${args[0]}" present`);
    }
}
```

Example of using it:
> ${this | func : myFunc : one : two}

...to invoke `myFunc("one", "two")` on `this` - the parameter object itself.

**Q:** Why didn't we implement the filter to simply use `value` itself as function?<br/>
**A:** Because in that case, we will have no call context for the function (`this` value inside the function)

Otherwise, we could just do:

```ts
class FuncFilter implements IFilter {
    transform(value: any, args: string[]): any {
        if (typeof value === 'function') {
            return value.apply(null, args);
        }
        throw new Error(`Filter "func" expected function "${value}" present`);
    }
}
```

...and call it like so `${myFunc | func : one : two}`, but the function will have no `this` call context then.

### Date Filter

Below we implement `date` filter that accepts one optional argument to determine how to format a date:

* `short` (default), i.e. ` 09-11-2025; 11:21`
* `long`, i.e. ` 09-Nov-2025; 11:17:21`

```ts
class DateFilter implements IFilter<Date | number, string> {
    transform(value: Date | number, args: string[]): string {
        const d = value instanceof Date ? value : new Date(value);
        const day = String(d.getDate()).padStart(2, '0');
        const hour = String(d.getHours()).padStart(2, '0');
        const minute = String(d.getMinutes()).padStart(2, '0');
        if (args[0] === 'long') {
            const month = d.toLocaleString('default', {month: 'short'});
            const second = String(d.getSeconds()).padStart(2, '0');
            return `${day}-${month}-${d.getFullYear()}; ${hour}:${minute}:${second}`;
        }
        const month = String(d.getMonth() + 1).padStart(2, '0');
        return `${day}-${month}-${d.getFullYear()}; ${hour}:${minute}`;
    }
}
```

Or a more flexible solution, using a library like [dayjs] and accepting the formatting string as an argument:

```ts
class DateFilter implements IFilter<Date | number, string> {
    transform(value: Date | number, args: string[]): string {
        return dayjs(value).format(args[0]);
    }
}
```

### Replace In File

The example below reads an input file, replaces all variables, and writes the result into the output file.

It is implemented to handle a text file of any size, without memory overload, processing it line-by-line,
while assuming that a valid variable cannot be split into multiple lines.

```ts
import {createFormatter} from 'custom-string-formatter';
import {createReadStream, createWriteStream} from 'node:fs';
import * as readline from 'node:readline';
import {EOL} from 'node:os';

const format = createFormatter({
    format: (value: any) => (value ?? 'null').toString()
});

interface IReplaceInFileOptions {
    sourceFile: string;
    destFile: string;
    values: { [key: string]: any };
}

async function replaceInFile(opts: IReplaceInFileOptions) {
    const input = createReadStream(opts.sourceFile);
    const output = createWriteStream(opts.destFile);
    const rl = readline.createInterface({input, crlfDelay: Infinity});
    for await(const line of rl) {
        output.write(format(line, opts.values) + EOL);
    }
    output.end();
}
```

I tested it under Windows 11 and Node v24, and it took roughly 100ms to process an XML file with 100,000 lines in it,
and with 99% of time spent in the line-by-line processing, which isn't very efficient, so further optimization is possible.

For example, if we try caching the output as shown below, the speed improves twice:

```ts
interface IReplaceInFileOptions {
    sourceFile: string;
    destFile: string;
    values: { [key: string]: any };
    cacheSize?: number;
}

async function replaceInFile(opts: IReplaceInFileOptions) {
    const input = createReadStream(opts.sourceFile);
    const output = createWriteStream(opts.destFile);
    const rl = readline.createInterface({input, crlfDelay: Infinity});
    const cs = opts.cacheSize ?? 10000;
    let cache: string = '';
    for await(const line of rl) {
        cache += format(line, opts.values) + EOL;
        if (cache.length > cs) {
            output.write(cache);
            cache = '';
        }
    }
    output.write(cache);
    output.end();
}
```

But it still can be faster, if we replace the standard (old) `readline` with our own reader that supports caching, but that's pushing it out of scope here.

**UPDATE**

Just for sports, I tried to implement a faster alternative to `readline`, as below:

```ts
function readLinesFast(file: string): AsyncIterable<string> {
    const rs = createReadStream(file, {encoding: 'utf-8'});
    const i = rs[Symbol.asyncIterator]();
    let cache: string[] = [];
    let lb = false; // line break
    return {
        [Symbol.asyncIterator]: () => ({
            next: async () => {
                if (cache.length < 2) {
                    const {value: v, done} = await i.next();
                    if (!done) {
                        const lines = v.replace(/\r/g, '').split('\n');
                        if (cache.length && !lb) {
                            cache[0] += lines.shift();
                            cache.push.apply(cache, lines);
                        } else {
                            cache = lines;
                        }
                        lb = v[v.length - 1] === '\n';
                    }
                }
                if (cache.length) {
                    const value = cache.shift();
                    if (cache.length || value) {
                        return {value, done: false};
                    }
                }
                return {value: undefined, done: true};
            }
        })
    };
}
```

My tests however showed that it is only 30% - 35% faster than `readline`, so perhaps not worth a custom solution.

[dayjs]:https://github.com/iamkun/dayjs
