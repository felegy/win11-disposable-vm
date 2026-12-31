---
name: git
description: Commit, push and open pull requests with the maintainer's name and message format, without using or changing anybody's git or gh configuration. Use before the first commit, amend, rebase, push or gh command of a session, for the title of a pull request, and when git wants a password, an SSH key or a signature.
---

# Git and GitHub

Commits carry the name `felegy <felegy@gmail.com>`. GitHub is reached over HTTPS with the login of `gh`. The personal configuration on the machine is neither used nor changed.

## Never

- Do not change a configuration. This covers any `git config` that writes, `git remote set-url`, `gh auth login`, `logout`, `switch`, `refresh` or `setup-git`, `gh config set`, and an edit of `~/.gitconfig`, `~/.config/git`, `~/.config/gh` or `.git/config`. The maintainer works in the same clone. What git itself notes there for a branch is fine.
- Do not go around the setup with `-c user.…`, `--author`, `GIT_AUTHOR_…`, `--no-verify`, `-S`, an SSH address or a token in a URL.
- Do not print the token. These commands do that: `gh auth token`, `gh auth git-credential`, `git credential fill`. Your context goes to the cloud.
- Do not push, open a pull request, tag, or rewrite what is on GitHub, unless the user asked for it.

## Steps

1. Once per session, check who you are:

   ```bash
   git var GIT_AUTHOR_IDENT; git var GIT_COMMITTER_IDENT   # felegy <felegy@gmail.com>, twice
   echo "$GIT_CONFIG_GLOBAL"                               # /nonexistent/gitconfig
   git remote get-url --push origin                        # starts with https://github.com/
   gh api user --jq .login                                 # felegy; only needed before a push or pull request
   ```

   Something else? Do not commit. See [when it stops](#when-it-stops).
2. Branch from a fresh `main`: `git fetch origin`, then `git switch --no-track -c <name> origin/main`.
3. Read `git status --short` and `git diff`. Only this change, and no output of a real machine.
4. `run-checks` for what changed.
5. `git add` with file names, not `-A` or `.`: the maintainer's own ignore list may not be active here.
6. Commit with a message as below, in single quotes: `git commit -m '~ FIX …'`. If the hook refuses it, correct the message.
7. On request: `git push -u origin HEAD`. If `main` moved on, rebase the commits that are not on GitHub yet. No force push to `main`.
8. On request: `gh pr create --title '<same format>' --body-file <file>`.

## Commit message

`<sign> <CODE> <message>`

- **Sign:** `+` feature added/extended, `-` feature reduced/removed or any deletion, `~` any modification.
- **Code** (3 uppercase letters, refines the change):
  - `ADD` add, `FIX` fix, `REF` refactor, `UPD` update, `UPG` upgrade, `CHG` change
  - `DEL` delete something unnecessary as a simplification, with no effect on behavior
  - `REM` remove a feature, API endpoint, etc. (decommissioning)
  - `DEP` deprecate: still works but must no longer be used (the phase before `REM`); always uses the `~` sign, e.g. `~ DEP api call is deprecated`
- **Example:** `~ FIX Handle null summary in forecast endpoint`

In this repository:

| Change | First line |
|---|---|
| new collector, command, test or document, or an existing one can do more | `+ ADD Collector for connected displays` |
| wrong behavior, or a wrong statement in a document | `~ FIX Refuse a plan with two documents` |
| same behavior, better structure | `~ REF Split the plan parser` |
| content brought up to date | `~ UPD Verified facts after the second host run` |
| newer version of the SDK, a package or an action | `~ UPG YamlDotNet to the next minor version` |
| other behavior, limit or default on purpose | `~ CHG Lower the output limit of the journal` |
| unused code or text is gone, nothing behaves differently | `- DEL Unused fixture` |
| a command, capability or contract field is gone | `- REM Option --raw` |

- English, and one line that says what the commit does. A body only if the change does not show the reason: an empty line, then short sentences.
- One change per commit. If two codes fit, make two commits.
- No `Co-Authored-By` and no session link. The format has none, and the settings switch them off.
- The title of a pull request has the same format, because a squash merge makes it the commit message.

## How it is set up

`env` in `.claude/settings.json` gives every command of a session its own git configuration. It wins over every file and writes none.

| Setting | Effect |
|---|---|
| `GIT_CONFIG_GLOBAL=/nonexistent/gitconfig` | `~/.gitconfig` is not read, and a write to it fails. Not `/dev/null`: as root, `git config --global` replaces that device with a file |
| `user.name`, `user.email` | the name, also against a value in `.git/config` |
| `commit.gpgSign=false` | no signature: the signing key belongs to the maintainer |
| `credential.https://github.com.helper` and `.username` | the token comes from `gh`, and only while `felegy` is its active account |
| `url.https://github.com/.insteadOf`, `GIT_ALLOW_PROTOCOL` | SSH addresses of GitHub become HTTPS, SSH is refused. The remote itself stays as it is |
| `GIT_ASKPASS`, `GIT_TERMINAL_PROMPT` | no other program is asked for a password |
| `core.hooksPath=eng/git-hooks` | `commit-msg` checks the first line. Nothing is installed in `.git/hooks` |

Another agent, or a session that did not load the file, sets the same values in the same command line, from the root of the repository:

```bash
eval "$(jq -r '.env | to_entries[] | "export \(.key)=\(.value | @sh)"' .claude/settings.json)"
```

## When it stops

| Sign | Reason and way out |
|---|---|
| Another name, or `GIT_CONFIG_GLOBAL` is empty | The settings are not loaded. Claude Code reads them only if it starts in the root of the repository and the folder is trusted. Use the line above, and tell the user |
| `could not read Password for 'https://felegy@github.com'` | `gh` is not signed in, or another account is active. The user has to act, see below |
| `gh: not found` | `gh` is not in `PATH`. On the laptop it comes from Homebrew |
| `without workflow scope` | The login may not change `.github/workflows`. The user runs `gh auth refresh --hostname github.com --scopes workflow` |
| `transport 'ssh' not allowed` | An address outside of GitHub. Take the HTTPS one |
| `could not lock config file /nonexistent/gitconfig` | A program wanted to change the user's configuration. This is the protection at work: do without that program |
| `gh` gives 403 in a cloud session | The platform signs in there and offers only a part of the API: no `gh pr`, no `gh api user`. Put title and text of the pull request into the answer |

The user signs in, in a terminal of their own:

```bash
gh auth login --hostname github.com --git-protocol https --scopes workflow
```

"Authenticate Git with your GitHub credentials?" gets the answer No there. Yes writes into `~/.gitconfig`, and nothing here needs it.
