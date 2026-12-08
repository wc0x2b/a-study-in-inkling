# The bench prompt

Each run started in a clone of
[backhand](https://github.com/wcampbell0x2a/backhand) at commit `2de4081`, and
ran this command with a time limit of 4 hours:

```sh
maki -p --yolo --output-format stream-json --verbose \
  -m openrouter-128k/thinkingmachines/inkling-2-mini "<prompt>"
```

The `openrouter-128k` provider is in [The config files](files.md). After the
run, the bench added 6 hidden tests to the `backhand` package and ran them and
`cargo clippy -- -D warnings` with the `v2` feature.

This is the full prompt:

```text
Add read support for squashfs v2 to backhand. This repository is the backhand workspace. backhand already reads squashfs v3 in backhand/src/v3. Use that code as the model for v2, and keep v4 and v3 as they are.

Test images: download these four files to backhand-test/test-assets/test_v2/. Each image holds apple1.txt to apple4.txt, and appleN.txt holds the text "appleN" and a newline. Use these links exactly. The raw.githubusercontent.com links give small Git LFS pointer files, not the images.
- https://media.githubusercontent.com/media/onekey-sec/unblob/main/tests/integration/filesystem/squashfs/squashfs_v2/little_endian/__input__/squashfs_v2.0_le.bin
- https://media.githubusercontent.com/media/onekey-sec/unblob/main/tests/integration/filesystem/squashfs/squashfs_v2/little_endian/__input__/squashfs_v2.1_le.bin
- https://media.githubusercontent.com/media/onekey-sec/unblob/main/tests/integration/filesystem/squashfs/squashfs_v2/big_endian/__input__/squashfs_v2.0_be.bin
- https://media.githubusercontent.com/media/onekey-sec/unblob/main/tests/integration/filesystem/squashfs/squashfs_v2/big_endian/__input__/squashfs_v2.1_be.bin

Reference: the C reader in sasquatch. Clone it with `git clone --depth 1 https://github.com/onekey-sec/sasquatch /tmp/sasquatch`. The v2 on-disk structures are in squashfs-tools/squashfs_compat.h, and the v2 reader is in squashfs-tools/unsquash-2.c. Compare them with the v3 code in the same files to find what is different in v2.

The API must be:
- A `v2` cargo feature in backhand/Cargo.toml, as `v3` is, and the same feature in backhand-test/Cargo.toml.
- A module `backhand::v2`. `backhand::v2::filesystem::reader::FilesystemReader` must have `from_reader_with_offset_and_kind`, `files` and `file(..).reader()`, which work as they do in v3. The file nodes are `backhand::v2::filesystem::node::InnerNode::File`.
- The kinds `LE_V2_0`, `BE_V2_0`, `LE_V2_1` and `BE_V2_1` in `backhand::kind`, with the names "le_v2_0", "be_v2_0", "le_v2_1" and "be_v2_1".
- An image that is not valid, for example one that is cut short, gives an error and does not panic.

Add tests in backhand-test/tests/v2.rs that read each of the four images and check the name and the content of each file. Do not change the existing tests.

When you are done, these commands must pass:
- cargo test -p backhand-test --features v2 --test v2
- cargo clippy -p backhand --features v2 -- -D warnings
```
