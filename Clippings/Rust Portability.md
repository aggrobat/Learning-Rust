No — a normal Rust executable is **not universally portable**.

It’s ahead-of-time compiled, but the output is usually tied to a **target triple**, which includes things like:

- **CPU architecture**: x86\_64, ARM64, etc.
- **Operating system**: Windows, Linux, macOS, etc.
- **ABI / environment**: e.g. GNU vs MSVC on Windows, glibc vs musl on Linux

So if you compile a Rust program for:

- **x86\_64 Linux**, it generally won’t run on **Windows**
- **ARM macOS**, it generally won’t run on **x86\_64 Linux**
- even two Linux systems may differ if one expects different system libraries

What “give the executable to someone else” usually means is:

- you can distribute a **finished binary**
- they do **not** need Rust installed
- but they **do** need a compatible platform for that binary

### In practice

There are a few cases:

1. **Native executable**
	- Portable only to compatible systems
		- May also depend on shared system libraries
2. **Statically linked native executable**
	- More self-contained
		- Still not portable across OSes/architectures
		- But often easier to run on similar machines
3. **Cross-compiled binary**
	- You can compile for a different target than your own machine
		- Still each output is for a specific target
4. **WebAssembly**
	- More portable in the sense that any WASM runtime/browser can run it
		- But that’s a different compilation target, not the usual native executable model

### Short answer

A Rust executable is usually:

- **portable across machines with the same target compatibility**
- **not portable across all OSes and architectures**
- **independent of needing Rust installed on the destination machine**

So your intuition is right: **it depends on how you compile it and what target you compile for**.

If you want, I can also explain the difference between **source portability**, **binary portability**, and **cross-compilation** in Rust.