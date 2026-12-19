# Patched hyper

Branch `header-case-map-1.13.1`: upstream release **v1.13.1** plus the patch below. Consumers
wire it in from their workspace root:

```toml
[patch.crates-io]
hyper = { git = "https://github.com/westito/hyper", rev = "<commit>" }
```

## The patch

One file, `src/ext/mod.rs`:

- `HeaderCaseMap` is `pub` (upstream: `pub(crate)`), with a doc paragraph on what it does on a
  client request.
- A constructor, client feature only:

  ```rust
  #[cfg(feature = "client")]
  pub fn from_spellings<I>(spellings: I) -> Self
  where
      I: IntoIterator<Item = (HeaderName, Bytes)>,
  ```

It appends each `(name, spelling)` pair, so the n-th value of a name is written with the n-th
spelling. The encoder writes a spelling's bytes raw as the field name, so the constructor keeps a
spelling only when it equals its `HeaderName` ASCII case-insensitively and appends the name itself
(lowercase) in place of any other: the positions of the name's later spellings stay aligned, and a
caller can never write a different or malformed field name. The existing crate-private methods
stay crate-private.

hyper's HTTP/1 client encoder (`proto/h1/role.rs`, `Client::encode`) already writes original
spellings when the request's extensions hold a `HeaderCaseMap`
(`write_headers_original_case`), independent of any connection option; a name without a recorded
spelling falls back to the connection's casing (lowercase, or Title-Case under
`http1_title_case_headers`). Nothing else changes: a request without the extension is encoded
exactly as before, and HTTP/2 never reads it.

## Redoing it on a version bump

1. Cut a new branch from the new release tag and re-apply the two changes in `src/ext/mod.rs`.
2. Check that `Client::encode` in `src/proto/h1/role.rs` still reads `HeaderCaseMap` from the
   request extensions and writes through `write_headers_original_case`.
3. Update the version in this file, push the branch and move the `rev` in every consumer.
