# rust-url #1141 against Deno

[Commitkin](https://www.commitkin.com) runs downstream tests against library pull requests. This independent replay supplies the url crate to [Deno’s publish test](https://github.com/commitkin/demo-deno-url). Neither project is involved in this demo.

The two snapshots of [servo/rust-url #1141](https://github.com/servo/rust-url/pull/1141) are 51f71580e2d8a58eb98b53fdb139dfffa13571bf and 25137be1fc1d35cc8ea7d43fc0a02166b023a483. Both declare version 2.5.8. The code changes which path characters are percent-encoded, including the caret in a package version range.

Only the standalone url/ crate, root README and licenses are included. The nested fuzz workspace, sibling crates and upstream automation are omitted. Three sibling path references in Cargo.toml use their existing registry version requirements. The crate’s license symlinks are replaced with copies of the same MIT and Apache 2.0 notices. The original source files and tests are unchanged.
