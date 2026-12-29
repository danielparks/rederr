# Change log

All notable changes to this project will be documented in this file.

## main branch

* Added change log.
* Updated anyhow to avoid [RUSTSEC-2026-0190] (likely did not affect rederr).
* Interpret `rederr command --separate` as running `rederr -- command --separate` rather than `rederr --separate -- command` (thanks to [@chuchiajui] for [PR #80]).

[RUSTSEC-2026-0190]: https://rustsec.org/advisories/RUSTSEC-2026-0190
[@chuchiajui]: https://github.com/chuchiajui
[PR #80]: https://github.com/danielparks/rederr/pull/80
