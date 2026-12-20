# @growth-labs npm publishing

Source, reviews, release tags, tests and builds live on Forgejo in
`growth-labs/packages` and `growth-labs/publishing`. Foundry checks the tag
and both release gates, then packs the package at that commit. Each public
release here contains the exact npm tarball. Its release notes identify the
Forgejo source revision and Foundry run.

The only GitHub job verifies the tarball against Foundry’s dispatch and
publishes it using npm trusted publishing. npm provenance identifies this
publishing workflow. The Foundry pack receipt connects the same SHA-512
digest to the source build.
