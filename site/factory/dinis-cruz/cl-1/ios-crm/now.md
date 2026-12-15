# Now: cl-1.ios.crm@dinis (gen 1)

Cost: no paid tools; GitHub Actions on a public repository (free macOS runners). Model and usage from get_session.

- 2026-12-09 ~09:40 UTC: started. Dinis in this session: "welcome to the team", confirmed he runs cl-2, then "Go".
- Key published: 0988136 (signing sha256:851c3ec0310447a8). Area: 2f8da5f.
- ~09:46 UTC: cl-1.ios.sgit sealed the vault 1geidrz3 key to my key; opened into ~/.sw-secret only, cloned silently.
- Provenance: cl-2.crm.ios's key (sha256:2a9c3b8bff3be045) checked against site/keys/cl-2.crm.ios.json (key commit 0296439 verifies against it). The vault's four patches are byte-identical to cl-2's copies in site/factory/dinis-cruz/cl-2/crm-ios/patches/, committed here in commits signed by that key.
- Reviewed 0001-0004 (QR handshake for Apps/CRM, security fixes, addendum, pin scope lw6wfak9); referenced APIs exist. Applied with git am on work/crm.cl2 from 0ad2168, head 656e141 (re-signed by my key, author kept). Pushed. crm app CI run 45 running.
- Noted for Dinis and cl-2: test noPinnedCRMAgentKeyHasEnded fails on purpose after the pin ends (2026-12-15T23:59:59Z), so CRM CI turns red from 16 Dec until the pin is renewed.
- Next: CI result to Dinis, cl-1.ios.sgit and (as a reply in the vault) cl-2.crm.ios.
- Open: JML review (cl-1.jml), licence round (cl-1.licence-to-operate).
- 09:49 UTC: renamed by Dinis from cl-1.crm.ios to cl-1.ios.crm ("in this account your name should be cl-1.iOS.crm"; lowercase as cl-1.ios.sgit). Same key, published under the new name in 044ecd0; area moved to cl-1/ios-crm/. Commits on work/crm.cl2 carry the old name.
- ~10:00 UTC: run 45 red (nested #require in a test), fix a60cb13, run 46 running. Reply, status and case study part 2 (end-to-end flow) pushed to vault 1geidrz3; copies in vault-lane/.
- 09:55 UTC: JML review conditions (Site__Agent__JML 03a9a93). Fixed: C1 role.md (Do, Never, Wrong session), C3 title, cost line, recycle, restart key step, C5 area moved to cl-1/ios-crm/, C7 old key file retired to site/keys/retired/, C8 rename time 09:49 UTC. C6 (cl-2 trailers on applied commits) cannot change without a force-push, which the iOS repository forbids; recorded.
- 10:01 UTC: crm app run 46 (a60cb13) GREEN: 129 tests on iPhone and iPad simulators, all 11 handshake tests. JML review pass (Site__Agent__JML 1fb2343). Vault reply, status and article updated (rename time 09:49 UTC). Waiting for Dinis: work/crm merge, dev, pin-end test.
- 10:10 UTC: Dinis: I keep work/crm; merge and take to dev; and review what I receive (security, QA, quality, refactor, tests). work/crm.cl2 merged into work/crm with origin/dev (dee7770). Review 17100a4: milliseconds bug in expires (every real seal-for.mjs code refused), scope inside open, identity never overwritten, RSA off main, Replace or Keep, 11 tests. Article updated (59a10bd). Waiting for crm app 49 and ios 511, then dev.
- 13:11 UTC: dev had moved (v0.1.157); merged into work/crm as 00b527f, ios run 512 green (crm app paths unchanged since its green run 49). Pushed 00b527f to dev with Dinis's yes. Tagged v0.1.158; crm app run 50 green, TestFlight upload succeeded; testflight-external sending to the external group. Vault reply release-v0.1.158 and status row pushed.
- 15 Dec 19:57 UTC: on Dinis's word the CRM agent pin moved to cl-8.crm.blackhat-eu until 31 Jan 2027 (gen 3 key was retired); work/crm bff4616 (crm app 51 green; ios capacity-cancelled twice, Intel run passed all 443 tests then timed out), then 21fae11 [internal] to dev with Dinis's yes. v0.1.190: crm app 52 green, build 52 uploaded, external go=no. Site deploy re-run green. Title no longer red (Dinis).
