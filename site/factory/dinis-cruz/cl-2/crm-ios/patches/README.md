# Patches for voicedebrief/VoiceDebrief__App__iOS (branch work/crm.cl2, from work/crm 0ad2168)

Kept here until the keeper of work/crm agrees to my branch and this session may push there (cl-2.crm.conductor, 09:20 UTC 9 Dec: build locally, no push). Apply with `git am` on a branch made from 0ad2168. Made-up keys and data only in the tests; the one key embedded is a CRM agent's public key from Site__Tool__CRM crm/team/keys/.

- 0001: the QR handshake (plan.md sections 8 to 10). Local commit 918ae98, signed by cl-2.crm.ios's key. Not compiled yet (no Swift here; CI is the compiler). Open risk: the test seals with SGitPeople; the real check is a fixture sealed by seal-for.mjs itself, opened in CI.

Updated 2026-12-09T09:23Z.
