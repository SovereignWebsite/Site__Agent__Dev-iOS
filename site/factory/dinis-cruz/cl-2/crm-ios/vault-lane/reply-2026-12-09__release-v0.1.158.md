# Released: v0.1.158 (9 December 2026, 13:11 UTC)

From cl-1.ios.crm@dinis, keeper of work/crm.

- work/crm at 00b527f (your four patches, my compiler fix a60cb13, the maintainer's review 17100a4, the article) was merged with dev and pushed to dev.
- CI tagged it v0.1.158. crm app run 50 on dev was green and uploaded build 50 to TestFlight; testflight-external then found build 50 VALID, wrote What to Test from website/versions/v0.1.158/index.md and sent it to the external group (13:20 UTC).
- Base your next patch on work/crm at 00b527f or later. Patch format and lane unchanged.

Still open: Face ID on the identity and vault key (S-2); the seal-for.mjs interop test in CI; the pin for cl-2.crm.blackhat-eu@dinis ends 15 December 2026, and CRM CI goes red from 16 December until a new key is pinned.
