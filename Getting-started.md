# Building
The project uses a standard cargo setup, it will also require it to be installed through `rustup`.
```
$ cargo build
```
It uses nightly features but the [rust-toolchain.toml](https://github.com/RoxDevs/descript/blob/dev-stash/rust-toolchain.toml) does not require anything else, so you might see it downloading a particular release for the first build.

# File structure
* Cargo.toml : Standard
* src/
 1. ast.rs : AST structs and enums
 2. parser.rs : Actual parsers 
 3. lib.rs : Standard gateway file, also enables nightly features