# win11-disposable-vm

A clean Windows 11 for each recorded demo, on a Linux notebook. Windows is installed by hand once. Every demo runs in a copy that takes milliseconds to create and is thrown away afterwards. The host is [laptop-custom-ubuntu-26](https://github.com/felegy/laptop-custom-ubuntu-26), and OBS on the host records the screen.

Status: design. There is no tool yet. The next step is milestone M0.

| Document | Content |
|---|---|
| [docs/design.md](docs/design.md) | architecture, state, commands, open decisions |
| [docs/verified-facts.md](docs/verified-facts.md) | what was tested or looked up, and what was not |
| [.github/prompts/](.github/prompts) | the original brief and one brief per milestone |
| [CLAUDE.md](CLAUDE.md) | rules for coding agents |

To work on a milestone, start Claude Code in the root of the repository and type `/milestone M0`.
