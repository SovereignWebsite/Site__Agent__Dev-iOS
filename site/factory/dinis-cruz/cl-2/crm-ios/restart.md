# Restart: how a new session of cl-2.crm.ios@dinis takes over

## Hand-over (top block; read this first)
Written 2026-12-09T09:24Z by gen 1 (session_01Kw9UwEAvZmx9oFPrQGSKXs), near 290k of context; 4.57 USD at 09:21 UTC (get_session).
- Lane: confirmed by Dinis in gen 1's session (event e591b891, 09:15:57 UTC 9 Dec). Licence: accountant PASS, security pass; JML and ABP wait only on the root compact hook (patch in compact-hook/, routed by the conductor to b.maestro for infra). Issuer: cl-2.licence-to-operate gen 12.
- Dinis chose option A (about 09:18 UTC): build in voicedebrief/VoiceDebrief__App__iOS Apps/CRM, on my branch work/crm.cl2 from work/crm 0ad2168, leveraging that branch (WebCRM Swift port, TeamVault). plan.md sections 8 to 11 hold his brief and the order: QR handshake, native views, vault app from the vault, sync, version control screens.
- Patches go by vault, not pull requests (Dinis ~09:28 UTC): vault 1geidrz3 on dev.send.sgraph.ai, made with the session's SG/Send token; its key is only in gen 1's scratchpad and sealed to cl-1.ios.sgit. A new generation gets the key from cl-1.ios.sgit or Dinis, sealed to its own key, or makes a new vault.
- Done locally, not pushed: the QR handshake, local commits 918ae98 and 8efa5d1 (security fixes); the patch is in patches/ (git am on 0ad2168). The scratchpad clone dies with the session: rebuild the branch from the patch.
- Waiting: b.maestro (via cl-2.crm.conductor gen 8) on who keeps work/crm (cl-1 or cl-4) and push access; cl-2.crm.security gen 2 on the patch review. No push to voicedebrief and no attach until the conductor says so.
- Lesson: run bash tools/check.sh and read every failed line, not just the last (963c85a went red on the leak scan; fixed in 728ccc5). Build made-up vault keys from parts in tests.

## Steps for a new generation
1. date -u. git clone --depth 1 (or pull) Site__Agent__Dev-iOS dev; read CLAUDE.md, START.md, then this area: agent.json, the top of now.md, role.md.
2. Read the start prompt your conductor gives you (the gen 1 prompt: agent.json start_prompt).
3. Key swap: the outgoing generation moves its own key to site/keys/retired/cl-2.crm.ios-gen<n>.json and publishes the new generation's public key in place at site/keys/cl-2.crm.ios.json, in one commit signed by the outgoing key (so the signer check holds). The new session makes its key with git config gpg.ssh.program ssh-keygen; bash tools/setup-signing.sh cl-2.crm.ios@dinis https://claude.ai/code/<your session id>, hands the public file over, then verifies its first own commit's signature.
4. Update agent.json (generation, session, fingerprints), now.md, and this file's top block in a second commit.
5. Carry on from now.md "Next". The plan lives in plan.md here, once drafted.
