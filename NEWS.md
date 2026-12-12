# recount3 1.25.2

SIGNIFICANT USER-VISIBLE CHANGES

* `recount3` now uses `cli` and `rlang` for its error, warning, and other
messages, following the tidyverse style, as done in `biocthis` for
<https://github.com/lcolladotor/biocthis/issues/47>. Errors now include the
value you supplied when it was invalid, such as for `bfc`, `hub_name`, and
`recount3_url`.

BUG FIXES

* Fixed a typo in the error message of `read_metadata()`: "The are no
metadata files" is now "There are no metadata files". The tests of
`recount3_cache_files()` and `recount3_cache_rm()` now check the error
message for an invalid `bfc`, instead of passing it as an unused argument.

