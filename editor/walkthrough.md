## Fit a retry into an RPC deadline

Returns [retry now or after wait, attempt budget after wait, attempts left]. The minimum is the shortest useful child duration. Invalid arguments and nonfinite results return an empty vector.

1. Open an empty file named `martin-demo.blyx`.
2. Type `blyx-martin-demo` and select **Martin — runnable example**. You can also use **Snippets: Fill File with Snippet**.
3. Choose **Blyx: Run File** from the command palette. Change an argument near the end of `fn main()` to try another input.

Expected output

```text
1
40
2
```

[Work through the example in the browser](https://www.blyx-lang.space/play?example=package-martin)
