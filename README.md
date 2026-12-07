# Darner doorway rendering

A source patch for Darner v2026.12.04.01. It clears the known opaque reflection target to zero when hardware and software ray tracing are off and the title's reflection-miss pass is skipped. This prevents old render-target pixels from being reused on shiny surfaces. An explicit setting can still enable the alternate-view lookup for shader variants. A separate scheduling patch bases the slow pipeline limit on the actual worker pool, including explicit caps and the low-memory default.

Upstream base is commit `9b288a707e4a0e0ced054d53d7da00178c9d0a59` from [Darner](https://git.gtahub.st/TrustNo1/Darner).

From a clean checkout at that commit, apply the two files from the `patches/` directory with `git apply`. Build with `cargo build --locked --profile fast -p darner` and verify the mirror policy with `cargo test --locked -p darner-gpu --lib miss_tests`.

For an RT-off interior lighting comparison, use Darner's Custom preset and test the stock ambient estimate, fog cap, and optional `DARNER_AMBIENT_AIR_ROOM=1` on the same save and camera path. These lighting switches are upstream features. Measure rendered frames separately from frame generation.

Contents are restricted to the patch, its instructions, and the GPL license. Darner and its trademarks belong to their respective maintainers. This is an independent experiment.
