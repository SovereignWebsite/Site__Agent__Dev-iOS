# A compaction hook for the Site__Agent__Dev-iOS root (a proposal, not live)

The licence round (cl-2.abp gen 5, cl-2.jml gen 10, cl-2.security gen 10, 9 Dec 2026) asks for a SessionStart "compact" hook at this repository's root. The root is not my area: its keeper (conductor@ios.PrompTugal.dinis) or infra puts it there, on Dinis's word.

To apply, at the root: copy `settings.json` here to `.claude/settings.json` (no such file exists today; `.claude/` holds only `commands/`) and `after-compact.sh` to `.claude/hooks/after-compact.sh`.

What it does after a compaction: prints the reload steps, the agent named by the active public key in `site/keys/` whose `session` is this session, whether git signing is set, and the paths (never the text) of that agent's area files from `site/factory/index.json`. It reads no secret folder and prints no key, token or file text. Logic unchanged from Site__Agent__ABP's hook.
