# Building
The project uses a standard cargo setup, it will also require it to be installed through `rustup`.
The project uses LLVM 16, it can be downloded from [the github releases](https://github.com/llvm/llvm-project/releases/tag/llvmorg-16.0.3).
```
$ LLVM_SYS_160_PREFIX=<path to extracted llvm release file> cargo build
```
or on windows it is
```
> set "LLVM_SYS_160_PREFIX=<path to extracted llvm release file>" && cargo build & set "LLVM_SYS_160_PREFIX="
```
*NOTE: I do not have windows have not tested the above command, please confirm if it works*

It uses nightly features but the [rust-toolchain.toml](https://github.com/RoxDevs/descript/blob/dev-stash/rust-toolchain.toml) does not require anything else, so you might see it downloading a particular release for the first build.

# Libraries
The following are the core libraries required
* chumsky
* llvm-sys

## Resourses
- [chumsky](https://github.com/zesterer/chumsky/blob/main/tutorial.md)
- [llvm-sys](https://llvm.org/docs/tutorial/) *it is just the C bindings, so no change in the API*

# File structure
* Cargo.toml : Standard
* src/
    * ast.rs : AST structs and enums
    * parser.rs : Actual parsers 
    * lib.rs : Standard gateway file, also enables nightly features