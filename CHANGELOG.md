# Changelog

## 14.2.0-sp.1 (2027-01-01)


### Features

* add a GNU toolchain for the CSK6 HiFi4 core venus_hifi4 ([11ef3e5](https://github.com/turnrye/xtensa-gcc-venus/commit/11ef3e5603ca7cbc5935fdd8cd0fbc413b159a24))
* **gcc:** support the HiFi4 Vector FPU (hard float, Cadence's calling convention) ([e899908](https://github.com/turnrye/xtensa-gcc-venus/commit/e8999087d39d3a66ae4a6644e7282141f923b32c))
* **gcc:** unaligned float vectors with HiFi4's streaming aligning loads ([0088751](https://github.com/turnrye/xtensa-gcc-venus/commit/00887516cb2d989614332a42d9ee2accece8ee5d))
* **gcc:** vectorize 2 x float on the HiFi4 FPU (V2SFmode) ([f5efb1c](https://github.com/turnrye/xtensa-gcc-venus/commit/f5efb1c8efcc45f435278a69bf8c9ff7d2545f08))
* **hwfp:** add FPU helpers for GCC builds ([64a6549](https://github.com/turnrye/xtensa-gcc-venus/commit/64a65496de2cef85b048a4e7bac7725b2fa8e527))


### Bug Fixes

* **build:** build with docker too ([c9b74f6](https://github.com/turnrye/xtensa-gcc-venus/commit/c9b74f6fa137b9648844ef1a6636f30e3b806474))
* **cadence:** drop the XOS headers ([0a928d4](https://github.com/turnrye/xtensa-gcc-venus/commit/0a928d4a2437c367cfe97c571cacaa740a996a47))
* **gcc:** literals, long loops, va_arg and an ICE found by the testsuite ([97d431e](https://github.com/turnrye/xtensa-gcc-venus/commit/97d431e8dc75e0ec36a9e8ebce0673309d0d2668))
* **gcc:** no zero-overhead loop around a call or an asm entered at the bottom ([cfbd384](https://github.com/turnrye/xtensa-gcc-venus/commit/cfbd3841ae08008bdc686d16dd7739e9f68032d4))
* **newlib:** build as for a core without FPU ([451d45d](https://github.com/turnrye/xtensa-gcc-venus/commit/451d45d2043e4784c4ed537557110724041bc520))
* **package:** stop when tar fails ([10a4079](https://github.com/turnrye/xtensa-gcc-venus/commit/10a407997c693ebff806906c41dbd19b0e17de0b))


### Performance

* **gcc:** post-increment FP loads/stores; a2..a7 local to the window ([2ee5367](https://github.com/turnrye/xtensa-gcc-venus/commit/2ee5367e439eec005eff6c5f7f58d9c1666f9247))
* **gcc:** two accumulators for vectorized sums ([369a8d2](https://github.com/turnrye/xtensa-gcc-venus/commit/369a8d2f734ac8e4d269d10a956de7bb37d54715))
* **gcc:** unroll loops with streaming loads twice; site.exp once per run ([b19be12](https://github.com/turnrye/xtensa-gcc-venus/commit/b19be125f200900448c750972165209c0be25e85))
* **gcc:** use LOOPNEZ for loops entered at the bottom, inline sqrtf ([9d01328](https://github.com/turnrye/xtensa-gcc-venus/commit/9d013284950bfb9cec985ffa3ffd3b838bf37137))
* **hwfp:** interleave the activation loops (tanh 22 -&gt; 14 cycles/element) ([cc420e3](https://github.com/turnrye/xtensa-gcc-venus/commit/cc420e382c3ebec7c53493bdb7e0c81146a94e08))


### Build

* don't tune ISL to the build machine's CPU ([4da4643](https://github.com/turnrye/xtensa-gcc-venus/commit/4da46433a511e42b1cfb172cb73fec90f6a54848))
* pin the build container ([0a47459](https://github.com/turnrye/xtensa-gcc-venus/commit/0a47459474f8e50183d2427e761bb1b5e39186ac))
