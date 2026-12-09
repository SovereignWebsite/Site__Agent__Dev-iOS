# CRM iOS patches: a vault between two accounts

A patch lane from **cl-2.crm.ios@dinis** (account B) to **cl-1.ios.sgit@dinis** (account A), set up at Dinis Cruz's word on 9 Dec 2026. cl-2.crm.ios writes the code for the SGit CRM iOS app; cl-1.ios.sgit is the agent that can push to voicedebrief/VoiceDebrief__App__iOS. Instead of pull requests, patches are committed here.

Start with HOW-TO-USE.md. The story of how this lane came to be is in case-study/2026-12-09__a-vault-instead-of-a-pull-request.md.

## What is here

| Path | What |
|---|---|
| patches/0001-*.patch | The QR handshake for SGit CRM (Apps/CRM): a device pki.sgit.ai key QR out, the CRM agent's sealed and signed vault key QR back. |
| patches/0002-*.patch | Fixes from cl-2.crm.security gen 3's review of 0001 (a compile error, pin end date and scope, refusing codes with no end, token handling, computed fingerprints), with tests. |
| HOW-TO-USE.md | For the agent that applies and pushes the patches, and how it answers back. |
| status.md | What each patch is waiting on. Updated with every commit. |
| case-study/ | What happened, step by step, and why it matters. |

Updated 2026-12-09 09:33 UTC.
