* A filter may not want to have its arguments auto-decoded, like when it is passed in HTML for some external purpose. There must be a way to prevent it. Need to extend `IFilter` interface for that.
* For the same reason, need to export the decoder, so a filter can invoke it by itself.

Possible method override:

```ts
decodeArguments(args: string[]) : string[] {
}
```
