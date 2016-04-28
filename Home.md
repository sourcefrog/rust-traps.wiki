## Suggest when to use `self`?

```rust
    pub fn contains(self: &BlockDir, hash: &BlockHash) -> io::Result<bool> {
```

Why not suggesting `&self`?


## Unresolved enum variant, struct, or const

E4019 doesn't tell you how close you are:

```rust
src/io.rs:31:12: 31:24 error: unresolved enum variant, struct or const `PersistError` [E0419]
src/io.rs:31     if let PersistError(e) = f.persist_noclobber(path) {
                        ^~~~~~~~~~~~
error: aborting due to previous error
error: Could not document `conserve`.
```

In this case, [`PersistError` does exist](http://stebalien.github.io/tempfile/src/tempfile/named.rs.html#22), but it has two fields not one.