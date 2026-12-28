# The Blood that Aorta needs

Aorta builds extensions with `blood build --emit staticlib --host-trap`. The [0.0.25 release](https://github.com/anomalyco/blood/releases/tag/v0.0.25) lacks this flag.

**VERIFIED** on Blood 0.0.25 with the fork's changes. A single-threaded Postgres backend can handle a trap in C without setting up a jump buffer on every call. See `compiler/llvm/unit/export.blood` (`export_host_boundary_ir`). The two `--host-trap` tests in `compiler/drive/build/targets_tests.blood` compiled and ran on macOS arm64, including nested calls and calls after a trap.

[`install.sh`](../../install.sh) handles this for users. To build the [pinned commit](pin) in a checkout, use `git`, clang and the official Blood 0.0.25 release.

```sh
SEED=/path/to/0.0.25/blood tool/blood/build.sh
```

Run the `export PATH` command that the build prints. Both compilers report 0.0.25. The `pin` file beside the built executable records the full fork commit. [`tool/linux/run`](../linux/run) builds that same commit in its container.

To move to another commit, change it in `pin`, with the release that compiles it and its checksums if that changes too, and in every `package.blood` under `tool/` that takes a package from Blood, run `blood pkg lock` in `tool/`, then run all tests.
