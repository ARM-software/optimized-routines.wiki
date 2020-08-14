## Upcoming releases
### 20.08 (Aug 2020) release
* Planned release date - Week of Aug 10th
* Bug fixes
  * strcmp-mte nul check
  * strncmp-mte with large size
  * arm memcpy with large size (CVE-2020-6096)
* String routines performance improvements
  * strlen
  * memmove with backward copy
* Benchmarking code for strings and memory routines
  * strlen

### 20.11 (Nov 2020) release
* Tentative release date - Week of Nov 9th
* Features - To be confirmed

### Future
* String routines performance improvements
  * memset
  * memcmp
* Benchmarking code for strings and memory routines
  * memset
* Scalar Math routines
  * exp10, exp10f
  * erf, erfc, erff, erfcf
  * log10, log10f
* Vector math routines (NEON)
  * log10, log10f
  * erf, erfc
  * atan, atanf
* Vector math routines (SVE)
  * erf, erfc
  * atan, atanf
  * exp, expf
  * log, logf
  * sin, sinf
  * cos, cosf