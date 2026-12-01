# Xstage-Use

A skill for coding agents with a shell (Claude Code and similar) that work with [Xstage](https://xstage.co/?utm_source=github&utm_medium=repo&utm_campaign=xstage-use).

It tells the agent what to do, what to confirm with you and what to check in each situation:

- make motion from text or from a video
- find motion in the Xstage store
- download or export results (BVH, FBX)
- upload characters and retarget motion onto them

The agent calls the Xstage API with `curl` and your personal token. Paid runs always show the price and wait for your yes.

## Files

- `SKILL.md`: the playbook, situation by situation
- `reference.md`: call shapes, fields, limits and error codes

## Install

1. Issue a personal token on the token page of your [Xstage account menu](https://xstage.co/?utm_source=github&utm_medium=repo&utm_campaign=xstage-use).
2. Put the token in the environment variable `XSTAGE_TOKEN`, or in the file `~/.xstage/token` (permission 600).
3. Copy this folder into your agent's skills folder (for Claude Code: `~/.claude/skills/xstage-use/`).

## License

The files in this repository are under the MIT License. Use of the Xstage API follows the [Xstage Terms of Use](https://xstage.co/terms/TERMS_OF_USE?utm_source=github&utm_medium=repo&utm_campaign=xstage-use).
