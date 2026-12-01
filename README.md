# Briev TextMate grammar

TextMate grammar for **Briev** (`.bv`), the language of the
[Briev compiler](https://github.com/Randozart/briev-lang).

- `briev.tmLanguage.json` — scope `source.briev`, file type `.bv`.

This is the grammar used by the [Briev VS Code
extension](https://github.com/Randozart/briev-lang/tree/main/syntax-highlighter);
it is mirrored here so [GitHub
Linguist](https://github.com/github-linguist/linguist) can vendor it for
syntax highlighting on github.com.

## Briev in one screen

```briev
import "std/io.bv";

// Contracts are the source of truth: [precondition][postcondition].
defn to_celsius(f: Float) [true][term >= -273.15] -> Float {
    term (f - 32.0) * 5.0 / 9.0;
};

let balance: Int = 100;
let min_balance: Int = 10;

// A reactive transaction: fires while its precondition holds, settles when the
// postcondition does.
txn withdraw [balance > min_balance][balance >= min_balance] {
    balance = balance - 50;
    term;
};

node report [balance == 50][true] {
    Print#(to_celsius(212.0) as String);
    endprogram 0;
};
```

## License

Apache-2.0 WITH LLVM-exception — see `LICENSE` and `NOTICE`.
