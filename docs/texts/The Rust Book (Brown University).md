## ch01-02
https://rust-book.cs.brown.edu/ch01-02-hello-world.html

AG: program contains just a function definition, but this function is called when the program is executed because …
>  The `main` function is special: It is always the first code that runs in every executable Rust program.

The `!`:
> For now, you just need to know that using a `!` means that you’re calling a macro instead of a normal function and that macros don’t always follow the same rules as functions.

What Rust is:
> Rust is an _ahead-of-time compiled_ language, meaning you can compile a program and give the executable to someone else

But does that someone else need other prerequisites, e.g. the same OS or the same architecture? Or is the executable truly portable? The book doesn't say, but I know that Rust can compile to WebAssembly, which is portable across platforms. So I guess it depends on how you compile it. (Dive deeper with [Rust Portability](Clippings/Rust%20Portability.md).)

## ch01-03
https://rust-book.cs.brown.edu/ch01-03-hello-cargo.html

> Cargo is Rust’s build system and package manager.

**New project:**
> Git files won’t be generated if you run cargo new within an existing Git repository

*The top-level project directory is just for README files, license information, configuration files, and anything else not related to your code.*

**Converting existing code to a project:**
*One easy way to get that Cargo.toml file is to run* `cargo init`

```
cargo run
```
If there is no modification of *src*: Cargo does **not rebuild.**

**Does code compile?** Check with:
```
cargo check
```

*An additional advantage of using Cargo is that …
… the commands are the same no matter which operating system you’re working on.* 

https://rust-book.cs.brown.edu/ch01-03-hello-cargo.html#building-for-release

 **Want Cargo to watch your files?** – You can use plugins like [cargo-watch](https://crates.io/crates/cargo-watch) for this purpose.

## ch02-00
https://rust-book.cs.brown.edu/ch02-00-guessing-game-tutorial.html
```
cargo new guessing_game
```
AG: Rust Style: *Underscores*

```
use std::io;
```
we need to bring the `io` input/output library into scope.

https://rust-book.cs.brown.edu/ch02-00-guessing-game-tutorial.html#processing-a-guess
- What is **The Prelude**?

https://rust-book.cs.brown.edu/ch02-00-guessing-game-tutorial.html#storing-values-with-variables
> In Rust, variables are immutable by default

[`String`](https://doc.rust-lang.org/std/string/struct.String.html) is a string type provided by the standard library that is a growable, UTF-8 encoded bit of text.

https://rust-book.cs.brown.edu/ch02-00-guessing-game-tutorial.html#receiving-user-input