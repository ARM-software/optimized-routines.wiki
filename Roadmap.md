## Upcoming releases
### 20.05 (May 2020) release
* Tentative release date - Week of May 25th.
* New functionality (64-bit Arm)
  * string: Optimized MTE variants of strlen, strnlen, strchr, strchrnul, strrchr, memchr, memrchr, strcpy, stpcpy, strcmp, strncmp
  * string: Changes to support BTI
  * string: New optimized memrchr, strnlen
* Performance improvements (Neoverse N1)
  * strchr/strchrnul: 21% improvement on long strings
  * strrchr: 11% improvement
  * strnlen: 130% improvement on long strings, 50% on short strings
* Benchmark and tests
  * string: New memcpy benchmark
  * string: Cleanup testsuite and improve test coverage

### 20.08 (Aug 2020) release
* Tentative release date - Week of Aug 10th
* Features - To be confirmed

### Future
* String routines performance improvements
  * memset
  * strlen
  * memcmp
* Benchmarking code for strings and memory routines
  * memset
  * strlen
* Math routines
  * erf
  * exp10
