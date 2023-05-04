# Building
The project uses a standard cargo setup, it will also require it to be installed through `rustup`.
```
$ cargo build
```
It uses nightly features but the [rust-toolchain.toml](https://github.com/RoxDevs/descript/blob/dev-stash/rust-toolchain.toml) does not require anything else, so you might see it downloading a particular release for the first build.

# Libraries
The following are the core libraries required
* chumsky

## Recourses
- [chumsky](https://github.com/zesterer/chumsky/blob/main/tutorial.md)

# File structure
* Cargo.toml : Standard
* src/
    * ast.rs : AST structs and enums
    * parser.rs : Actual parsers 
    * lib.rs : Standard gateway file, also enables nightly features