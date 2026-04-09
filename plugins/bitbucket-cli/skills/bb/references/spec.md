# bb CLI — Condensed Command Reference

> Version: 0.17.6 | Source: https://github.com/avivsinai/bitbucket-cli

---

## Global Flags

| Flag | Description |
|------|-------------|
| `--dry-run` | Show what would happen without changes (aliases: `--noop`, `--what-if`) |
| `-o, --output string` | Output format: `json`, `yaml`, or `table` |
| `-p, --profile string` | Override the active profile |
| `--debug` | Enable DEBUG-level logging |
| `-v, --verbose` | Verbose output |
| `--stop-on-error` | Halt on first error |
| `--warn-on-error` | Warn on errors but continue |
| `--ignore-errors` | Continue silently on errors |
| `--config string` | Config file path |

---

## Aliases

| Short | Full |
|-------|------|
| `bb pr` | `bb pullrequest` |
| `bb pipe` / `bb pp` / `bb pipelines` | `bb pipeline` |
| `bb key` | `bb gpg-key` |
| `bb account` | `bb user` |
| `bb repo` | `bb repository` |
| `get`, `show`, `info`, `display` | interchangeable get subcommands |
| `create`, `add`, `new` | interchangeable create subcommands |
| `delete`, `remove`, `rm` | interchangeable delete subcommands |
| `update`, `edit` | interchangeable update subcommands |

---

## Profiles

```
bb profile create  -n <name> [-u <user>] [--access-token <token>] [--default] [--default-workspace <ws>]
bb profile update  <name>
bb profile delete  <name> [--all]
bb profile get     <name> [--current]
bb profile list
bb profile use     <name>        # set default profile
bb profile which                 # print active profile name
bb profile authorize             # OAuth2 browser flow
```

---

## Workspaces

```
bb workspace list                          [--query <q>] [--page-length <n>]
bb workspace get <slug-or-id>              [--members] [--member <m>] [--columns <cols>]
bb workspace permission list               [--query <q>] [--sort <col>] [--columns <cols>]
bb workspace permission get
```

---

## Repositories

```
bb repo list       [--workspace <ws>] [--project <p>] [--role all|owner|admin|contributor|member]
                   [--language <lang>] [--is-private] [--sort <col>] [--columns <cols>]
bb repo get        <slug> [--workspace <ws>] [--forks]
bb repo create     <slug> [--workspace <ws>] [--project <p>] [--name <n>] [--description <d>]
                   [--language <lang>] [--main-branch <b>] [--private|--public]
bb repo update     <slug>  (same flags as create)
bb repo delete     <slug>  [--workspace <ws>]
bb repo clone      <slug>  [--workspace <ws>] [--destination <dir>] [--protocol https|git|ssh]
                   [--user <u>] [--password <pw>] [--ssh-key-file <path>] [--bare]
bb repo fork       <slug>  (same flags as create)
```

---

## Projects

```
bb project list    [--workspace <ws>] [--query <q>] [--sort <col>]
bb project get     <key>   [--workspace <ws>]
bb project create  [--workspace <ws>] [--key <k>] [--name <n>] [--description <d>] [--is-private]
bb project update  <key>   (same flags as create)
bb project delete  <key>   [--workspace <ws>]

bb project reviewer list   [--workspace <ws>] [--project <key>]
bb project reviewer get    [--workspace <ws>] [--project <key>]
bb project reviewer add    [--workspace <ws>] [--project <key>]
bb project reviewer delete <user-id>  [--workspace <ws>] [--project <key>]
```

---

## Pull Requests

```
bb pr list         [--repository <repo>] [--state open|merged|declined|superseded] [--query <q>]
                   [--sort <col>] [--columns <cols>] [--page-length <n>]
bb pr get          <id>   [--repository <repo>]
bb pr create       [--repository <repo>] [--title <t>] [--description <d>]
                   [--source <branch>] [--destination <branch>]
                   [--reviewer default|<id>] [--close-source-branch] [--draft]
bb pr update       <id>   [--title <t>] [--description <d>] [--destination <b>]
                   [--add-reviewer <id>] [--remove-reviewer <id>] [--close-source-branch]
bb pr approve      <id>   [--repository <repo>]
bb pr unapprove    <id>   [--repository <repo>]
bb pr merge        <id>   [--merge-strategy merge_commit|squash|fast_forward]
                   [--message <msg>] [--close-source-branch]
bb pr decline      <id>   [--repository <repo>]

bb pr activity list        [--repository <repo>] [--pullrequest <id>]
bb pr comment create       [--repository <repo>] [--pullrequest <id>] [--comment <text>]
                            [--file <f>] [--line <n>] [--from <n>] [--to <n>] [--parent <id>]
bb pr comment list         [--repository <repo>] [--pullrequest <id>]
bb pr comment get          <id>
bb pr comment update       <id>   [--comment <text>]
bb pr comment delete       <id>
bb pr comment resolve      <id>
bb pr comment reopen       <id>
```

---

## Issues

```
bb issue list      [--repository <repo>] [--state open|new|closed|...] [--query <q>]
bb issue get       <id>   [--repository <repo>] [--changes]
bb issue create    [--repository <repo>] [--title <t>] [--description <d>]
                   [--kind bug|enhancement|proposal|task] [--priority trivial|minor|major|critical|blocker]
                   [--assignee myself|<id>]
bb issue update    <id>   (same flags as create, plus --version)
bb issue delete    <id>
bb issue vote      <id>
bb issue unvote    <id>
bb issue watch     <id>
bb issue unwatch   <id>

bb issue comment create    [--repository <repo>] [--issue <id>] [--comment <text>]
bb issue comment list      [--repository <repo>] [--issue <id>]
bb issue comment get       <id>
bb issue comment update    <id>   [--comment <text>]
bb issue comment delete    <id>

bb issue attachment list           [--repository <repo>] [--issue <id>]
bb issue attachment download <path> [--destination <dir>] [--progress]
bb issue attachment upload   <file> [--progress]
bb issue attachment delete   <path>
```

---

## Pipelines

```
bb pipe list       [--repository <repo>] [--query <q>] [--sort <col>]
                   [--page-length <n>] [--limit <n>]
bb pipe get        <uuid-or-build-num>   [--repository <repo>]
bb pipe trigger    [--repository <repo>] [--branch <b>] [--commit <hash>] [--tag <t>]
                   [--pattern <name>] [--variable KEY=VALUE]
bb pipe stop       <uuid-or-build-num>   [--repository <repo>]

bb pipe step list  [--repository <repo>] [--pipeline <id>] [--show-logs-command]
bb pipe step get   <uuid-or-name>  [--pipeline <id>] [--show-logs-command]
bb pipe step logs  <uuid-or-name>  [--pipeline <id>]
bb pipe step cases <uuid-or-name>  [--pipeline <id>]
bb pipe step report <uuid-or-name> [--pipeline <id>]
```

---

## Branches

```
bb branch list     [--repository <repo>] [--sort <col>] [--columns <cols>] [--page-length <n>]
```

---

## Commits

```
bb commit list     [--repository <repo>] [--query <q>] [--sort <col>] [--columns <cols>]
```

---

## Artifacts

```
bb artifact list       [--repository <repo>] [--query <q>] [--sort <col>]
bb artifact download   <filename>  [--destination <dir>] [--progress]
bb artifact upload     <filename>  [--progress]
bb artifact delete     <filename>
```

---

## Components

```
bb component list  [--repository <repo>] [--query <q>] [--sort <col>]
bb component get   <id>   [--repository <repo>]
```

---

## Users

```
bb user me         [--emails] [--columns <cols>]
bb user get        [--columns <cols>]
```

---

## SSH Keys

```
bb ssh-key list    [--user <u>] [--sort <col>]
bb ssh-key get     [--user <u>]         # by fingerprint
bb ssh-key create  [--user <u>] [--name <label>] [--key <val>|--key-file <path>] [--expires-on <date>]
bb ssh-key delete  <id>  [--user <u>]
```

---

## GPG Keys

```
bb gpg-key list    [--user <u>] [--sort <col>]
bb gpg-key get     [--user <u>]
bb gpg-key create  [--user <u>] [--name <label>] [--key <val>|--key-file <path>]
bb gpg-key delete  <fingerprint>  [--user <u>]
```

---

## Cache

```
bb cache clear
```

---

## Conventions

- **Repo auto-detection**: `--repository` defaults to the repo inferred from the current directory's git remote.
- **Batch args**: Commands with `<..>` accept multiple space-separated values.
- **Output**: `-o json` / `-o yaml` for piping; default is table.
- **Filtering**: `--query` passes a filter expression to the API; `--columns` restricts columns shown.
- **Dry run**: `--dry-run` (also `--noop`, `--what-if`) shows what would happen without making changes.
- **Config**: `~/.config/bitbucket/config-cli.yml`; override with `--config <path>`.
