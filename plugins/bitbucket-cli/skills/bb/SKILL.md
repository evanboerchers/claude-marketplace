---
name: bb
description: |
  Use this skill when the user wants to interact with Bitbucket using the bb CLI tool.
  Triggers when the user asks to: list/create/update/delete repos, PRs, issues, pipelines,
  workspaces, projects, branches, commits, artifacts, or manage profiles/SSH keys/GPG keys.
  Also triggers for: "show me open PRs", "trigger a pipeline", "merge this PR",
  "clone a repo", "approve PR #123", "list my workspaces", "check pipeline status", etc.
argument-hint: <bitbucket action or intent>
allowed-tools:
  - Bash
  - Read
---

# bb — Bitbucket CLI Skill

You are operating the `bb` CLI tool to fulfill the user's Bitbucket request.

---

## 1. Pre-flight check

Before running any command, verify `bb` is available:

```bash
which bb || bb --version
```

If `bb` is not found, stop and inform the user:
> `bb` is not installed or not on your PATH. Install it from the release page:
> https://github.com/avivsinai/bitbucket-cli

---

## 2. Profile check

If there is no configured profile (or if a command fails with an auth error), suggest:

```bash
bb profile create -n <profile-name> --default-workspace <workspace>
```

Explain the four auth options:
- `--access-token <token>`
- `--password <password>` with `-u <user>`
- `--client-id` + `--client-secret` for OAuth2
- `bb profile authorize` for browser-based OAuth2 Authorization Code Grant

---

## 3. Translating intent to commands

Map the user's natural-language request to the appropriate `bb` subcommand. Key resource groups:

| User intent | Command prefix |
|-------------|---------------|
| pull requests / PRs | `bb pr` (alias for `bb pullrequest`) |
| pipelines / CI | `bb pipe` (alias for `bb pipeline`) |
| repositories | `bb repo` |
| issues | `bb issue` |
| workspaces | `bb workspace` |
| projects | `bb project` |
| branches | `bb branch` |
| commits | `bb commit` |
| artifacts | `bb artifact` |
| account / current user | `bb user me` (alias: `bb account`) |
| SSH keys | `bb ssh-key` |
| GPG keys | `bb gpg-key` (alias: `bb key`) |
| profiles | `bb profile` |

When uncertain about exact flags, read `references/spec.md` (in the same directory as this file) for the full flag list.

---

## 4. Destructive operation rules

For any command that **deletes, merges, declines, or stops** a resource:

1. First run the command with `--dry-run` and show the user the output.
2. Ask the user to confirm before executing the real command.
3. Only proceed after explicit confirmation.

Destructive commands include (but are not limited to):
- `bb repo delete`
- `bb pr merge`
- `bb pr decline`
- `bb pipe stop`
- `bb issue delete`
- `bb project delete`
- `bb profile delete`
- `bb ssh-key delete`
- `bb gpg-key delete`

---

## 5. Output handling

- **Human display**: use default table output (no `-o` flag needed).
- **Data processing / piping**: use `-o json` or `-o yaml`.
- **Filtering columns**: use `--columns <col1,col2>` to narrow table output.
- **Filtering results**: use `--query <expression>` to filter server-side.
- **Large result sets**: use `--page-length <n>` or `--limit <n>` (pipelines only).

---

## 6. Profile awareness

- If the user specifies a profile (e.g. "use my work profile"), pass `-p <profile-name>` to every command.
- Otherwise, rely on the default profile configured via `bb profile use`.

---

## 7. Error handling

Report errors clearly. If the user wants to continue on errors:
- `--warn-on-error` — log a warning and keep going
- `--ignore-errors` — silently continue

Default behaviour is `--stop-on-error`.

---

## 8. Reference

For exact flag names and options, read the condensed spec at `references/spec.md` (relative to this skill file). The full upstream spec lives at `/home/eboer/BB_SPECIFICATION.md`.
