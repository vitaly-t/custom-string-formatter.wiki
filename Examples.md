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
        throw new Error(`FuncFilter expected "${ctx.path}" to be a function`);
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

Above, the filter can only pass arguments into a function as strings. For a smarter filter, which can convert
arguments to correct types (using special syntax), see the example below.

```ts
class TypedFuncFilter implements IFilter {
    transform(value: any, args: string[], context: IPropertyContext): any {
        if (typeof value === 'function') {
            // Supporting typed arguments for strings that start with
            // the following letter (case-insensitive):
            //
            // B^ - for boolean, i.e. B^true, B^false, B^1, B^0
            // N^ - for number, i.e. N^123, N^-123.45
            // S^ - for string (default)
            // J^ - for JSON, i.e. J^{"a":123}
            // D^ - for Date, i.e. D^2025-11-09T12:34:56.789Z
            // R^ - for RegExp, i.e. R^/abc/i
            // A^ - for array, i.e. A^1,2,3
            // U^ - for undefined
            // E^ - (empty) for null
            args = args.map(a => {
                const m = a.match(/^([BNSJDRAUE])\^(.*)/i);
                if (!m) {
                    return a;
                }
                const val = m[2].trim();
                switch (m[1].toUpperCase()) {
                    case 'B':
                        return val === 'true' || val === '1';
                    case 'N':
                        return Number(val);
                    case 'J':
                        return JSON.parse(val);
                    case 'D':
                        return new Date(val);
                    case 'R':
                        return new RegExp(val);
                    case 'A':
                        return val.split(',').map(a => a.trim());
                    case 'U':
                        return undefined;
                    case 'E':
                        return null;
                    default:
                        return m[2]; // for S^
                }
            });
            return value.apply(context.parent, args);
        }
        throw new Error(`TypedFuncFilter expected "${context.path}" to be a function`);
    }
}
// inside formatter: filters = {tf : new TypedFuncFilter()}
```

So if we use it like so:
> ${myFunc | tf : B^true : N^123 : A^a,b,c}

...`myFunc` will receive arguments converted to correct types: `true`, `123`, `['a', 'b', 'c']`

Another example, showing it working well for JSON:

```ts
const obj = {
    msg: 'hello! :)',
    value: -12.34,
    list: ['first', 2, {one: 111}]
};

const flt = sanitizeFilterArgs(JSON.stringify(obj)); // stringify + sanitize our object

const s = format(`$<myFunc | tf : J^${flt}>`, {
    myFunc(param: any) {
        console.log(param);
        return 'something';
    }
});
console.log(s);
```

Output below shows that `myFunc` receives correct object:

```js
{ msg: 'hello! :)', value: -12.34, list: [ 'first', 2, { one: 111 } ] }
something
```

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