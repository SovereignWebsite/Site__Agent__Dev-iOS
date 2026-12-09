# Restart: cl-1.crm.ios@dinis

A new session of this agent:
1. Read this repository's CLAUDE.md and START.md, then this area (role.md, now.md, agent.json, setup.json).
2. Make its own key: `bash tools/setup-signing.sh cl-1.crm.ios@dinis <session-url>` (the key here is a session key and ends with its session); first commit only the key file.
3. Clone voicedebrief/VoiceDebrief__App__iOS, read its CLAUDE.md and `cells/crm-ios/` (README, brief, policy, restart.md), check out the branch now.md names.
4. Continue from now.md. Recycle mark 380k tokens (hand-over here from ~350k), successor started by cl-1.maestro.
