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
and with 99% of time spent in writing the output file line-by-line, which isn't very efficient, so further optimization
is possible.

