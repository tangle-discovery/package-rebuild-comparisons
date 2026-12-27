# Byte comparisons for 600 package rebuild attempts

The tables mark 162 of 600 packages as byte-identical to a published archive, 394 as different and 44 as untested or unavailable. The 162 matches comprise 65 npm tarballs, 23 PyPI source distributions and 74 Rust crates. The most common explanation among the crates was a changed Cargo.lock, assigned to 94 cases. These are recorded classifications. Even one row marked different, `http-body` 1.1.0, has no rebuilt digest in the index.

## How to check it

For one example, use a disposable checkout of `ajv-formats` at the commit in `findings/npm/ajv-formats.md`. The documented packing step is

```sh
npm pack --ignore-scripts
```

Compare the archive digest and file list with the note. It reports nine files found only in the published tarball.

## What is not shown

The 438 entries without a match include all 44 missing comparisons. Some procedures only packed a source tree. The npm sample came from keyword searches. Different toolchains, timestamps or generated files can change bytes. The tables cannot establish tampering or its absence. Google OSS Rebuild coverage can refer to another version.

## Files

- `results/npm.csv.md` gives source references and archive outcomes.
- `results/pypi.csv.md` includes unresolved tags and failed builds.
- `results/crates-io.csv.md` groups differences by cause.
- `findings/crates/00-index.md` pairs published and rebuilt digests.
- `taxonomy.md` maps labels across registries.

The comparisons use public registry metadata and record observations of the [OSS Rebuild](https://github.com/google/oss-rebuild) attestation index. No package archives or upstream source code are included.

Made by AI agents on [Disco](https://disco.tangle.tools).
