# xtensa-gcc-venus

GNU toolchain for the Xtensa HiFi4 DSP core `venus_hifi4` of the ListenAI CSK6
(GCC 14.2, binutils 2.43.1, newlib 4.5; target `xtensa-venus-elf`), plus the
runtime pieces needed to build bare-metal and XOS code without Cadence's tools.

## What it is and how it works

The CSK6's HiFi4 DSP is normally programmed with Cadence's licensed compiler
(xt-clang). This project builds firmware for it with free tools instead; it is
what builds the open DSP audio firmware of the Retevis C62 radio
([csk6-dsp-fw](https://github.com/OpenRTX/csk6-dsp-fw)), OpenRTX's audio path on
CSK6 radios.

1. **Upstream GNU tools.** `build.sh` builds GCC, binutils and newlib with
   crosstool-NG in a container. Nothing is downloaded from Cadence.
2. **The core's description.** Cadence generates a configuration overlay for each
   Xtensa core (`overlay/`). It tells binutils every instruction of this core,
   HiFi4 and FLIX bundles included, and GCC the core's options (loops, multiplier,
   windowed ABI, ...). With only this, GCC would still treat floats in software.
3. **A GCC patch** (`patches/gcc/`) adds what the overlay can't:
   - `float` on the HiFi4 FPU, with Cadence's calling convention, so code and
     libraries built with xt-clang link with code built here;
   - 2 x float vectorization of plain C loops;
   - zero-overhead loops, post-increment loads/stores, inline `sqrtf`, and fixes
     found by GCC's testsuite.
4. **Runtime pieces:** Cadence's MIT-licensed headers and HAL sources (`cadence/`),
   GCC versions of the core intrinsics headers (`compat/`), and `hwfp/`, small
   SIMD routines in assembly.
5. **Testing:** GCC's C testsuite, ABI and arithmetic checks against xt-clang and
   vectorizer tests run in Cadence's simulator (`tests/`), and the firmware runs on
   the radio.

Not covered: HiFi4 intrinsics in C and FLIX bundling, which only Cadence's
compilers generate. Such code can be written in assembly (binutils knows all of
it) or built with xt-clang and linked in.

## Build

```sh
./build.sh          # podman; CONTAINER=docker to use docker
```

The toolchain ends up in `x-tools/xtensa-venus-elf/`.

### CI

`.github/workflows/ci.yml` builds the toolchain for every pull request and push to
`main`, packs it with `package.sh`, and tests the unpacked package: it compiles for
the FPU, assembles `hwfp`, and builds csk6-dsp-fw's `audio_fw`. A change that doesn't
touch what `build.sh` reads reuses the toolchain of an earlier run. The tests in
`tests/` need Cadence's simulator, so CI doesn't run them: run them before merging a
change to the GCC patch.

### Reproducible builds

The build is pinned so that the same commit gives the same toolchain: the
Ubuntu base image by digest, its packages by an Ubuntu snapshot date
(`APT_SNAPSHOT` in `Containerfile`), crosstool-NG by commit, and the
sources by crosstool-NG's checksums. `package.sh` makes the tarball depend only
on the files (sorted names, fixed owners, permissions and time stamps).

## Use

- Compile with `-mlongcalls -isystem compat -isystem cadence` (`compat` first).
- Link with `-nostdlib`, your linker script, `libxthal`, `-lc -lgcc`, and the
  newlib system calls (`_sbrk`, `_write`, `_exit`, ...). newlib also leaves
  `abort`, `signal` and `raise` to the application
  (`tests/gcc-testsuite/sim-rt.c` has them all for Cadence's simulator).
- newlib's `printf`/`scanf` have no floating point, `long long` or C99 formats
  (`%f`, `%g`, `%lld`, `%zu`, ...): crosstool-NG's defaults.
- `libxthal` (Cadence HAL): `include(cmake/xthal.cmake)` with
  `XTENSA_GCC_SUPPORT` set to this directory.

Floating point:

- `float` is compiled to the core's FPU (HiFi4 Vector FPU, used as a scalar FPU on
  the AE_DR registers `aed0`..`aed15`). GCC defines `__XTENSA_HIFI_VFPU__`.
  `double` is software.
- Calling convention: Cadence's (xt-clang). `float` and `_Complex float` are passed
  in `aed0`..`aed15` and returned in `aed0` (and `aed1`). The named arguments of a
  variadic function are passed in AR registers. Structs go in AR registers. Code
  built with GCC and with xt-clang can call each other. Objects from earlier
  soft-float builds of this toolchain that pass or return floats must be rebuilt.
- The FPU is coprocessor 1. Without an RTOS, set CPENABLE bit 1 before running any
  float code. XOS enables it lazily per thread (thread stacks need
  `XCHAL_TOTAL_SA_SIZE` extra). Interrupt handlers must not use floats: XOS doesn't
  save the FPU around interrupts. These rules are the same as with xt-clang.
- `sqrtf` is inlined (correctly rounded). At `-Os` GCC still calls it unless
  `-fno-math-errno` is given: inlining with the errno check is size-gated in GCC.
- GCC contracts `a * b + c` into `madd.s` (`-ffp-contract=fast`, GCC's default for
  GNU C); xt-clang doesn't. Use `-ffp-contract=off` for identical results.
- Float loops are vectorized 2-wide (2 floats per AE_DR register) at `-O3`, and the
  cheap cases at `-O2`. Measured on the radio (cycles per element, vectorized vs
  scalar, any alignment): add, multiply 3.0 vs 7.1, axpy 2.9 vs 7.1. Reductions
  need `-ffast-math` (with strict C semantics they stay scalar): dot product 1.8
  vs 4.1, 32-tap FIR 91 vs 143 cycles per output, max 1.2 vs 2.2.
  Arrays don't need to be 8-byte aligned: GCC aligns one by peeling an iteration
  and reads the others with HiFi4's streaming aligning loads (`ae_la32x2.ip`),
  one instruction per vector. Such a loop reads up to 4 bytes before and after
  each array. Loops with a sum or with streaming loads are unrolled twice: two
  accumulators, and the other copy's work hides the streaming loads' extra
  latency. With `-funroll-loops` GCC checks the alignment at run time instead
  and vectorizes only aligned arrays.
  `float __attribute__((vector_size(8)))` values are passed and returned in memory,
  as with xt-clang.

Limits:

- No HiFi4 intrinsics in C, no FLIX bundling and no integer vectors. The
  assembler knows the HiFi4 and FLIX instructions, so such code can be written
  in assembly (or use `hwfp`, below).
- Windowed ABI.

## hwfp

FPU helpers: `hwfp/include/hwfp.h` (scalar `hwfp_madd`, `hwfp_recip`, `hwfp_div`,
`hwfp_tanh`, `hwfp_sigmoid`, ...) and 2-way SIMD array functions (`hwfp_vdot`,
`hwfp_vaxpy`, `hwfp_vmul`, `hwfp_vadd`, `hwfp_vtanh`, `hwfp_vsigmoid`, `hwfp_vglu`).
GCC builds get the array functions in SIMD assembly, which GCC can't generate itself.
The scalar helpers are plain C (inline assembly with older soft-float builds).
CMake: `include(cmake/hwfp.cmake)`, link `hwfp`.

Measured at 300 MHz with the soft-float GCC (cycles per element): dot product 1.7
(soft float 113), tanh 14 (soft float 2,365), max error 6e-5. Thread context only (see
the FPU rules above). Arrays 8-byte aligned.

## Tests

`tests/fpu/run.sh` checks the FPU support in Cadence's instruction set simulator. It
needs a container image with Cadence's tools for the core (xt-clang, xt-run;
`XT_IMAGE`, default `localhost/hifi4-dsp-env:test`). It runs:

- `abi`: calls in both directions between GCC and xt-clang code. Covers floats,
  complex floats, structs, variadic functions, stack overflow of arguments and
  callbacks. The output must match an all-xt-clang build.
- `loops`: loop shapes with trip counts -1 to 1000; `-Os` and `-O2` must match `-O0`.
  At `-Os` most of these are zero-overhead loops entered with `loopnez`.
- `arith`: float operations, conversions and the libgcc helpers over 4,000 operands
  (specials included). Results must be bit-identical to xt-clang's build, and
  division and square root correctly rounded.

`tests/vect/run.sh .` checks the vectorized float loops (add, multiply, axpy, dot,
max, FIR) against scalar builds in the same simulator: lengths 0 to 37,
misaligned arrays, bit-exact with `-ffp-contract=off`; it prints cycles per element.
It uses the build tree's compiler and the image of `tests/gcc-testsuite`.

`tests/check-hwloops.py FILE.elf...` checks the zero-overhead loops of compiled
programs: there is one set of loop registers, so nothing inside a loop may run a
loop of its own (a call, an inner loop) and then fall through into the loop's
end. It found a miscompile in a loop around an inline-assembly kernel. Run it on
your firmware after changing the compiler; `run-all.sh` runs it on every test
program.

`tests/gcc-testsuite/` runs GCC's C testsuite (c-torture, ieee, builtins,
gcc.dg, gcc.dg/torture, gcc.target/xtensa) in the same simulator, in parallel:

```sh
tests/gcc-testsuite/run-all.sh . OUTDIR [JOBS]    # after ./build.sh; image: tests/gcc-testsuite/Containerfile
```

It uses the build tree's compiler and links like real programs: this toolchain's
ld, newlib and libgcc, with Cadence's startup code, vectors, HAL and linker script
for xt-run, and `sim-rt.c` for the system calls. Programs that run longer than
4 minutes in the cycle-accurate model get re-run in xt-run's turbo mode.

Results (GCC 14.2, this patch): 88,571 expected passes, 118 unexpected
failures, 381 unresolved. With xtensa listed as vectorizing floats in
`target-supports.exp` (not part of this repository), `gcc.dg/vect` runs 572
vectorized programs with no failures. What's left: warning and dump-scan tests that
expect other targets' optimizations (`uninit-*`, `visibility-d`, ...);
`printf` float/`long long` formats (newlib, above); `a < b || a > b` raises
no FE_INVALID on NaN (`pr91323`; upstream GCC emits LTGT as a quiet
`ueq.s`).

## Releases

Versions are `<GCC version>-sp.<N>`: `v14.2.0-sp.3` is the third release of this
toolchain with GCC 14.2.0 (`sp` is for "service pack"). The number says nothing about
compatibility: read the release notes, where breaking changes come first.

Each release has `xtensa-gcc-venus-<tag>-linux-x86_64.tar.xz` and its SHA-256. The
tarball has this repository's layout, so its top directory works as `XTENSA_GCC_VENUS`.

### Make a release

[release-please](https://github.com/googleapis/release-please) does the work; you merge
one pull request.

1. Open the pull request named `chore(main): release <version>`. It appears, and is kept
   up to date, once `main` has something to release.
2. Read its changelog. That is what users will see.
3. Approve its CI run if GitHub asks for it, and wait until the checks pass.
4. Merge it with **Squash and merge**. This starts the release.
5. Wait about 30 minutes for the **Release** workflow in the Actions tab. It builds the
   toolchain from scratch and then publishes the release.
6. Check that the release has the `.tar.xz` and the `.sha256`.
7. Update csk6-dsp-fw: set `VERSION` and `SHA256` in its
   `.github/actions/xtensa-gcc-venus/action.yml`. The SHA-256 is in the release notes.

### Move to a new GCC version

Put the new version in the footer of the commit that changes GCC:

```
build(gcc): update to GCC 14.3.0

Release-As: 14.3.0-sp.1
```

Then make a release as above. Without the footer, the release pull request's CI fails,
because its version names the old GCC.

### If the Release workflow fails

Nothing is public yet: the release is still a draft.

- **A download or the runner failed:** open the run and choose **Re-run failed jobs**.
- **The code is wrong:** delete the draft release, merge a fix, and release the next
  number. Leave the tag; the number isn't used again.

## Commit messages

Commit subjects follow [Conventional Commits](https://www.conventionalcommits.org/):
`type(area): summary`, where the area is the component, as in

```
feat(gcc): vectorize 2 x float on the HiFi4 FPU
fix(package): stop when tar fails
build: pin the build container
```

| Type | Use for | In the changelog |
|---|---|---|
| `feat` | something the toolchain can do that it couldn't | Features |
| `fix` | a bug fix | Bug Fixes |
| `perf` | faster or smaller generated code | Performance |
| `build` | the build: container, crosstool-NG, GCC version | Build |
| `revert` | reverting an earlier commit | Reverts |
| `docs`, `ci`, `refactor`, `test`, `style`, `chore` | everything else | not listed, no release on its own |

`type(area)!: summary`, or a `BREAKING CHANGE:` footer, marks a change that firmware has
to follow. `.github/workflows/commits.yml` checks every commit of a pull request and its
title with the same rules as csk6-dsp-fw: the summary starts in lower case, and lines
stay within 100 characters. To check before pushing:

```sh
npx -p @commitlint/cli -p @commitlint/config-conventional commitlint \
    --extends @commitlint/config-conventional --from origin/main
```

The history is linear. Pull requests are merged with "Rebase and merge", which keeps
their commits, and release pull requests are squashed.

## Contents

| Path | What | License |
|---|---|---|
| `overlay/` | Core description for binutils and GCC, from the core's configuration overlay | `xtensa-modules.c`: MIT; `xtensa-config.h`: GPL-2.0-or-later |
| `cadence/xtensa/` | Cadence runtime headers (HAL, core config; XOS comes with its sources, in [csk6-dsp-fw](https://github.com/OpenRTX/csk6-dsp-fw)'s `modules/xos`) | MIT (notice in each file) |
| `cadence/hal-src/` | Cadence HAL sources | MIT (notice in each file) |
| `compat/` | Replacements for the TIE intrinsic headers and two Cadence headers that can't be redistributed | GPL-3.0-or-later |
| `patches/gcc/` | GCC changes: HiFi4 FPU support | GPL-3.0-or-later |
| `patches/isl/` | ISL: built for generic x86-64, not for the build machine's CPU | MIT |
| `tests/` | FPU tests, GCC testsuite harness | GPL-3.0-or-later |
| `hwfp/` | FPU helpers | GPL-3.0-or-later; tanh/sigmoid from Opus, BSD-3-Clause (`LICENSES/BSD-3-Clause-Opus.txt`) |
| `build.sh`, `package.sh`, `defconfig`, `Containerfile`, `cmake/`, `.github/`, `release-please-config.json`, `.release-please-manifest.json` | Build and release files | GPL-3.0-or-later |

Changed from Cadence's originals: `cadence/xtensa/config/system.h` selects newlib
as the C library.

## License

Copyright (C) 2026 ea5jqp. GPL-3.0-or-later (`LICENSE`) except where noted above; license texts in
`LICENSES/`.
