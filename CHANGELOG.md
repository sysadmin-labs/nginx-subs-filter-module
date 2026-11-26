# Changelog

## Unreleased

### Fixed

- The build no longer fails on GCC 15 with `return discards 'const'
  qualifier`.  `subs_memmem` hands back a writable pointer into the buffer it
  was given, as its own loop has always done, but GCC 15 carries the `const`
  of the argument into the result of `memchr`, which turned the single-byte
  shortcut into an error under `-Werror`.

- CI: the Test::Nginx cache is now keyed by the Perl build, not just by
  the runner OS.  When the hosted image moved to Ubuntu 26.04 the cached
  `~/perl5` tree was restored against a new interpreter and every test
  file died before its first assertion with `loadable library and perl
  binaries are mismatched`, taking Build & Test, A/UBSan and Valgrind
  down together.

## 0.6.5 (2026-11-01)

Taken over as a maintained fork of yaoweibin/ngx_http_substitutions_filter_module,
which last changed in 2022.  Its newest tag is 0.6.4, but its master branch
carries a lot of unreleased work on top of that tag: PCRE2 support, loadable
(dynamic) module support, the `subs_filter_bypass` directive and the
case-insensitive none-regex path.  This release is that master state, built
and tested against current nginx.

No behaviour of the module is changed in this release; the work here is the
build, the test harness and the packaging.  The FreeBSD port has shipped this
same master state (pinned to a commit, since upstream never tagged it).

The `t/` suite drives the filter through the nginx core `Test::Nginx`
(vendored under `t/lib`) and needs only core Perl.  `ci/subs_filter.sh`
fetches a page with curl and checks the fixed-string, case-insensitive and
regex-capture substitutions, and that a location without the filter is left
untouched.

Valgrind runs against that end-to-end driver, not the Test::Nginx suite: the
driver starts one foreground nginx under valgrind and stops it with QUIT, so
the pools are freed and a leak report would be the module's own; it is clean.
