# Record fingerprints

Migna's nightly proof files -- see https://migna.app/trust

A daily fingerprint of Migna's record. For each market close, `proofs/<close>.txt` holds one line:

    <close>  sha256 <hash>

where `<hash>` is the SHA-256 of that close's record file. Beside it, `<close>.txt.ots` is an [OpenTimestamps](https://opentimestamps.org)
proof that the line existed by then, anchored in the Bitcoin blockchain, which nobody here can change or back-date.

The record files themselves are not published here. Each is kept unchanged, so that when it is released anyone can check that its
SHA-256 equals the hash in its line, and that the line was stamped on its day: `pip install opentimestamps-client`, then
`ots verify proofs/<close>.txt.ots`.

See `NOTICE.md` for what this repository carried before 29 November 2026.

## The companies file

`companies/<close>.txt` holds `companies <close> sha256 <hash>`, where `<hash>` is the SHA-256 of
https://migna.app/record/companies.json as served for that close: the companies in the model portfolio, by name and date only. Its
`.ots` receipt proves the list existed by then.
