Some useful code examples of using `custom-string-formatter`.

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

Just for sports, I started working on the faster alternative to `readline`, as below, it just needs extra logic to handle lines being split by the buffer size. Otherwise, it is already 2 times faster.

```ts
function readLinesFast(file: string): AsyncIterable<string> {
    const rs = createReadStream(file, {encoding: 'utf-8'});
    const i = rs[Symbol.asyncIterator]();
    let cache: string[] = [];
    const nextLine = () => {
        const res = cache.length ? {value: cache.shift()} : {value: undefined, done: true};
        return Promise.resolve(res);
    }
    return {
        [Symbol.asyncIterator]: () => ({
            next: () => cache.length ? nextLine() : i.next()
                .then(data => {
                    if (!data.done) {
                        cache = data.value.replace(/\r/g, '').split('\n');
                        // TODO: Needs to handle the fact that the buffer splits the last line more often than not.
                    }
                    return nextLine();
                })
        })
    };
}
```