Some useful code examples of using `custom-string-formatter`.

* [Function Filter](#function-filter)
* [Date Filter](#date-filter)
* [Replace In File](#replace-in-file)

### Function Filter

To get a value from a function (possibly with parameters), you can implement a filter for that:

```ts
class FuncFilter implements IFilter {
    transform(value: any, args: string[], ctx: IPropertyContext): any {
        if (typeof value === 'function') {
            return value.apply(ctx.parent, args);
        }
        throw new Error(`Filter "func" expected "${ctx.path}" to be a function`);
    }
}
// inside formatter: filters = {func : new FuncFilter()}
```

Such filter is a good example of having to use the third parameter - property-resolution context as [IPropertyContext].

Example of using it:
> ${prop1.prop2.myFunc | func : one : two}

...to invoke `prop1.prop2.myFunc("one", "two")` with `this` (call context) set to the value of `prop2` (as parent object).

And when used with just one property name, like so:
> ${myFunc | func : one : two}

...then `this` will be set to the parameter-object itself as the parent / container.

### Date Filter

Date-formatting filter, using library [dayjs] and accepting the formatting string as an argument:

```ts
type DateInput = Date | number | string; // inputs that dayjs supports

class DateFilter implements IFilter<DateInput, string> {
    transform(value: DateInput, args: string[]): string {
        return dayjs(value).format(args[0]); // use dayjs to format the date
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
[IPropertyContext]:https://vitaly-t.github.io/custom-string-formatter/interfaces/IPropertyContext.html