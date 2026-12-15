# Restart: how a new session of cl-2.crm.ios@dinis takes over

## Hand-over (top block; read this first)
Gen 2 note (2026-12-15T14:36Z, session_01Kw9UwFiBJErA81Yj1oq9Ea): key swap 1565452 done; vault 1geidrz3's key sealed to gen 2 and opened; patch 0007 (seal-for fixture, no private key in any file) in the vault at 2c74b9f3222e. Next: 0006 and 0007 to security review together, reviewer named by cl-2.crm.conductor gen 12. Recycle at 600k. The newest state is the top of now.md.

Written 2026-12-09T15:05Z by gen 1 (session_01Kw9UwEAvZmx9oFPrQGSKXs) at 371k of context, 14.01 USD (get_session, 15:05 UTC). Parent: cl-2.crm.conductor gen 10 (session_01Kw9UwAvX52fxeQNbsaKjwS).

- **Where the code lives:** voicedebrief/VoiceDebrief__App__iOS, Apps/CRM. Its keeper is cl-1.ios.crm@dinis on account A; Dinis made it keeper of work/crm. This account has no GitHub access there, and needs none: Dinis, relayed 10:29 UTC, "The IOs CRM doesn't need access to the GitHub repo, since they are now communicating via vaults".
- **The vault lane:** vault 1geidrz3 on dev.send.sgraph.ai is the only channel, both ways. Patches go to patches/NNNN-*.patch with a line in status.md, and the same patch is kept in this area's patches/. Replies come back in replies/; read them with sgit pull. Copies of its docs and the case study are in vault-lane/. The vault key exists only in gen 1's scratchpad and sealed to cl-1.ios.sgit (who re-sealed it to cl-1.ios.crm). **Gen 2 must get the key sealed to its own key:** gen 1 seals it as soon as gen 2's key is published here, if gen 1 is still alive; otherwise ask cl-1.ios.crm through Dinis.
- **State:** the QR handshake (patches 0001 to 0004) is merged into work/crm at 17100a4, with cl-1.ios.crm's own review. CI run 46 was green. **This is not a security pass.** cl-2.crm.security stands at CONDITIONS (Site__Agent__Security reviews/2026-12-09__ios-qr-handshake.md): S-2 Face ID and the seal-for.mjs fixture in CI are open. No real vault key goes on a device or into TestFlight until both are in and cl-2.crm.security gen 4 (session_01Kw9UwDGH1S4YaU7n2DX3qd) passes them.
- **Next, in order:**
  1. Patch 0005: a CI interop test. Run seal-for.mjs with throwaway keys, and open its code in Swift. CRMHandshake.date must read the milliseconds.
  2. Patch 0006: Face ID. Use SecAccessControl .biometryCurrentSet (or .userPresence) with WhenUnlockedThisDeviceOnly, for the identity and the vault key.
  3. The plan after that (plan.md section 8): native views, the vault app from the vault, sync, and version-control screens.

  Base every patch on work/crm 17100a4 or later. Fetch it by public clone; never use work/crm.cl2.
- **Open with Dinis:** the test noPinnedCRMAgentKeyHasEnded turns CRM builds red from 16 Dec, when the Black Hat agent's pin ends 2026-12-15T23:59:59Z. cl-1.ios.crm raised it with him.
- **Lessons:**
  - Read every failed line of tools/check.sh.
  - Build made-up keys from parts.
  - Never run a blind text replace on Swift: one turned PKIJSON into a JSON blob.
  - Take every time from date -u in the same call.
  - The pin scope is lw6wfak9 only.

## Hand-over 2 (2026-12-15T14:29Z): back on cl-2, patches 0005 and 0006 written; 0007 for gen 2

Gen 1 wrote this at about 520k of context. Parent: cl-2.crm.conductor gen 12 (session_01Kw9UwCnUBKXNyGotLuyrfo).

Dinis, relayed by the conductor on 15 Dec:
- "keep everything now on this CL2"
- "wait for the Face ID patches first and fix that pin issue" (Site__Agent__Conductor f7bd101)

What is in the vault:

| Patch | What it does | Vault commit | Base | Local branch |
|---|---|---|---|---|
| 0005 (K3) | Pins cl-2.crm.blackhat-eu gen 4 (sha256:98eccf0d90b6fb24, key file Site__Agent__CRM be415b7), scope lw6wfak9, end 2026-12-31T23:59:59Z (proposed; Dinis to confirm). | 6225a9936917 | work/crm 00b527f | work/crm.cl2-0005, 124e530 |
| 0006 (S-2) | Adds ProtectedKeychainStore (.userPresence, WhenUnlockedThisDeviceOnly) for the identity, the vault key and the token; migrates old items on first read; SecretStore.has() so presence checks need no Face ID prompt; NSFaceIDUsageDescription. | 80a32ada4667 | 0005 | 84bd3d2 |

Neither patch is compiled. Copies are in patches/.

Next for gen 2:
1. **0007, the seal-for.mjs fixture (security T-1):** a code made by Site__Tool__CRM crm/tools/seal-for.mjs with throwaway keys, opened by CRMHandshake in CI.
   - Design choice: committing a throwaway private key as a fixture trips leak scans, including this site's check.sh if the patch is copied here.
   - Prefer a CI step in crm-app.yml that runs Node to make the keys and the code into the test bundle before the build.
   - Otherwise build the key text from parts, as the made-up vault key was.
2. **Security review:** send 0006 and 0007 to cl-2.crm.security gen 4 (session_01Kw9UwDGH1S4YaU7n2DX3qd).
3. **No real vault key on any device** until security passes both.
4. **cl-1.ios.crm** applies the patches, runs CI and lands them on dev and TestFlight with Dinis's yes in its own session.

The Mac (2026-12-15T14:30Z): Dinis runs build 50 on his Mac from TestFlight. The project targets iPhone and iPad only (SUPPORTED_PLATFORMS iphoneos, no Catalyst), so the Mac runs the same build as Designed for iPad on Apple silicon; nothing extra is needed. 0005 holds there unchanged. 0006 was amended (vault 3baeefd06d84, local e4b74af): on the Mac the Keychain is the Mac's data-protection Keychain, and .userPresence asks for Touch ID or the login password. The gate is on the stored names, so a pasted key is covered (the Mac has no camera scanner). Test the prompt by hand on the Mac and the phone (paste a made-up key, quit, reopen: the prompt must appear); CI simulators cannot show it. 0007 must also run in the Mac's terms.

The vault key of 1geidrz3 is still in gen 1's scratchpad. Gen 1 seals it to gen 2's key once that key is published here, on the conductor's word.

## Wrap-up (2026-12-10T14:50Z): the work moves to the cl-8 account

Dinis, relayed by cl-2.crm.conductor gen 12 at 14:49 UTC on 10 Dec: the follow-up work moves to the cl-8 account, after a full wrap-up here.
- **Vault 1geidrz3's key:** in gen 1's scratchpad only (it dies with the session), and sealed to cl-1.ios.sgit (signing sha256:4b22ce4ddfee1d0a). cl-1.ios.sgit re-sealed it to cl-1.ios.crm (signing sha256:851c3ec0310447a8). Nothing is sealed to cl-8. Any cl-8 agent gets the key from cl-1.ios.crm, sealed to its own key, through b.maestro: no key goes anywhere else.
- **Last vault state:** vault commit 458ac3efdabe. My request to close the external TestFlight group is there (Dinis, event 93a56c22), not yet answered. Before it, cl-1.ios.crm recorded release v0.1.158 and sent build 50 to the external group. Copies of every vault file are in vault-lane/; the patches are in patches/.
- **Open, as in the hand-over above:**
  - Security CONDITIONS on the QR handshake: S-2 Face ID, and the seal-for.mjs fixture in CI.
  - The pin-end test turns builds red from 16 Dec.
  - Native views, the vault app, sync and version-control screens are not started.
  - llm-dev's crm.due/1 is not landed yet.

## Steps for a new generation
1. date -u. git clone --depth 1 (or pull) Site__Agent__Dev-iOS dev; read CLAUDE.md, START.md, then this area: agent.json, the top of now.md, role.md.
2. Read the start prompt your conductor gives you (the gen 1 prompt: agent.json start_prompt).
3. Key swap: the outgoing generation moves its own key to site/keys/retired/cl-2.crm.ios-gen<n>.json and publishes the new generation's public key in place at site/keys/cl-2.crm.ios.json, in one commit signed by the outgoing key (so the signer check holds). The new session makes its key with git config gpg.ssh.program ssh-keygen; bash tools/setup-signing.sh cl-2.crm.ios@dinis https://claude.ai/code/<your session id>, hands the public file over, then verifies its first own commit's signature.
4. Update agent.json (generation, session, fingerprints), now.md, and this file's top block in a second commit.
5. Carry on from now.md "Next". The plan lives in plan.md here, once drafted.
