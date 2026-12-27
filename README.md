# CLI Design Agent Skill

![CLI Design agent skill: Commands + Help, Output + Errors, Terminals + CI](.github/readme-banner.svg)

Gives Claude Code, Codex and other coding agents design guidance for command-line tools used by people, scripts and CI jobs: arguments and flags, help text, output and streams, errors and exit codes, prompts, color, configuration and testing, with the differences between Unix/POSIX shells and Windows/PowerShell kept side by side.

**Status: early draft.** The reference pages are in place; scripts, assets and evaluations will be added over time.

## Install

### Quick install

This needs [Node.js](https://nodejs.org/en/download) 22.20 or newer and [Git](https://git-scm.com/downloads), and uses the open source [skills CLI](https://github.com/vercel-labs/skills):

```sh
npx skills add LevyBytes/AI-SKILL-cli-design
```

It asks which of your agents should get the skill, and whether to install it for the current project or your whole account. The CLI sends anonymous usage data to [skills.sh](https://www.skills.sh/), such as the repository, the skill and the agents you chose, and asks it for the skill's security audit results. Setting `DISABLE_TELEMETRY=1` turns off both.

### One copy for every agent

These commands make a skills folder, copy this skill into it, and link it into the folders Claude Code and Codex load skills from. Linking saves storage space: every agent and project uses the one copy in the skills folder instead of keeping a duplicate of its own, and an update to that copy reaches all of them. The example keeps the skills folder at `D:\dev\SKILLS` on Windows and `~/dev/SKILLS` on Linux, and names it with an environment variable, `DEVSKILLS`; any folder works. Copying the repository needs [Git](https://git-scm.com/downloads).

<details>
<summary>Windows directions - expand for commands</summary>

These commands run in PowerShell.

[`install_skill.py`](https://github.com/LevyBytes/AI-skill-drafting/blob/HEAD/scripts/install_skill.py), from the skill-drafting skill, does every step in this section in one run. It needs Python 3.12 or newer and Git. It prints each step as it goes; without `--apply` it prints the plan and changes nothing.

This downloads `install_skill.py` into the current folder:

```powershell
Invoke-WebRequest -UseBasicParsing -Uri "https://raw.githubusercontent.com/LevyBytes/AI-skill-drafting/HEAD/scripts/install_skill.py" -OutFile install_skill.py
```

This installs the skill: it saves `DEVSKILLS` as `D:\dev\SKILLS` for your Windows account when it is not saved yet, makes the folders, copies the repository into `SKILLS\cli-design` and links it into `~/.claude/skills` and `~/.agents/skills`. Open a new terminal afterwards so it has `DEVSKILLS`:

```powershell
python install_skill.py --repository https://github.com/LevyBytes/AI-SKILL-cli-design --skills-root "D:\dev\SKILLS" --apply
```

To run each step yourself instead:

This saves `DEVSKILLS` for your Windows account, so every terminal opened from now on has it:

```powershell
setx DEVSKILLS "D:\dev\SKILLS"
```

This sets `DEVSKILLS` in the current terminal too, since `setx` reaches only terminals opened afterwards:

```powershell
$env:DEVSKILLS = "D:\dev\SKILLS"
```

This makes the `dev` folder on drive D:, and changes nothing if it already exists:

```powershell
New-Item -ItemType Directory -Force -Path "D:\dev"
```

This makes the `SKILLS` folder inside `dev`, at the path `DEVSKILLS` holds:

```powershell
New-Item -ItemType Directory -Force -Path $env:DEVSKILLS
```

This copies the skill's repository into a folder of the skill's own name, `cli-design`, without the repository's `AI-SKILL-` prefix:

```powershell
git clone https://github.com/LevyBytes/AI-SKILL-cli-design "$env:DEVSKILLS\cli-design"
```

Linking takes four commands, which make the agents' skills folders and link the skill into them. [`link_skills.py`](https://github.com/LevyBytes/AI-skill-drafting/blob/HEAD/scripts/link_skills.py), from the skill-drafting skill, does all four in one run, and these two commands use it instead.

This copies the skill-drafting skill, which holds the script, into `SKILLS` the same way:

```powershell
git clone https://github.com/LevyBytes/AI-skill-drafting "$env:DEVSKILLS\skill-drafting"
```

This links the skill into `~/.claude/skills` and `~/.agents/skills`, making either folder when it is missing. The script reads the skills folder from `DEVSKILLS`, needs Python 3.12 or newer, and links every skill in `SKILLS` when `--skill` is left out:

```powershell
python "$env:DEVSKILLS\skill-drafting\scripts\link_skills.py" --skill cli-design --apply
```

Without the script, these four commands do the same by hand:

This makes Claude Code's personal skills folder, `~/.claude/skills`, and changes nothing if it already exists:

```powershell
New-Item -ItemType Directory -Force -Path "$HOME\.claude\skills"
```

This links the skill into it as a directory junction, a Windows folder link that needs no administrator rights, so Claude Code loads the copy in `SKILLS`:

```powershell
New-Item -ItemType Junction -Path "$HOME\.claude\skills\cli-design" -Target "$env:DEVSKILLS\cli-design"
```

This makes Codex's personal skills folder, `~/.agents/skills`, and changes nothing if it already exists:

```powershell
New-Item -ItemType Directory -Force -Path "$HOME\.agents\skills"
```

This links the skill into it the same way, so Codex loads the same copy:

```powershell
New-Item -ItemType Junction -Path "$HOME\.agents\skills\cli-design" -Target "$env:DEVSKILLS\cli-design"
```

</details>

<details>
<summary>Linux directions - expand for commands</summary>

These commands run in bash.

[`install_skill.py`](https://github.com/LevyBytes/AI-skill-drafting/blob/HEAD/scripts/install_skill.py), from the skill-drafting skill, does every step in this section in one run. It needs Python 3.12 or newer and Git. It prints each step as it goes; without `--apply` it prints the plan and changes nothing.

This downloads `install_skill.py` into the current folder:

```sh
curl -fsSLO https://raw.githubusercontent.com/LevyBytes/AI-skill-drafting/HEAD/scripts/install_skill.py
```

This installs the skill: it saves `DEVSKILLS` as `~/dev/SKILLS` in your shell's startup file when it is not saved yet, makes the folders, copies the repository into `SKILLS/cli-design` and links it into `~/.claude/skills` and `~/.agents/skills`. Open a new terminal afterwards so it has `DEVSKILLS`:

```sh
python3 install_skill.py --repository https://github.com/LevyBytes/AI-SKILL-cli-design --skills-root ~/dev/SKILLS --apply
```

To run each step yourself instead:

This saves `DEVSKILLS` in `~/.bashrc`, so every terminal opened from now on has it:

```sh
echo 'export DEVSKILLS="$HOME/dev/SKILLS"' >> ~/.bashrc
```

This sets `DEVSKILLS` in the current terminal too, since bash reads `~/.bashrc` only when a terminal starts:

```sh
export DEVSKILLS="$HOME/dev/SKILLS"
```

This makes the `dev` folder in your home folder, and changes nothing if it already exists:

```sh
mkdir -p ~/dev
```

This makes the `SKILLS` folder inside `dev`, at the path `DEVSKILLS` holds:

```sh
mkdir -p "$DEVSKILLS"
```

This copies the skill's repository into a folder of the skill's own name, `cli-design`, without the repository's `AI-SKILL-` prefix:

```sh
git clone https://github.com/LevyBytes/AI-SKILL-cli-design "$DEVSKILLS/cli-design"
```

Linking takes four commands, which make the agents' skills folders and link the skill into them. [`link_skills.py`](https://github.com/LevyBytes/AI-skill-drafting/blob/HEAD/scripts/link_skills.py), from the skill-drafting skill, does all four in one run, and these two commands use it instead.

This copies the skill-drafting skill, which holds the script, into `SKILLS` the same way:

```sh
git clone https://github.com/LevyBytes/AI-skill-drafting "$DEVSKILLS/skill-drafting"
```

This links the skill into `~/.claude/skills` and `~/.agents/skills`, making either folder when it is missing. The script reads the skills folder from `DEVSKILLS`, needs Python 3.12 or newer, and links every skill in `SKILLS` when `--skill` is left out:

```sh
python3 "$DEVSKILLS/skill-drafting/scripts/link_skills.py" --skill cli-design --apply
```

Without the script, these four commands do the same by hand:

This makes Claude Code's personal skills folder, `~/.claude/skills`, and changes nothing if it already exists:

```sh
mkdir -p ~/.claude/skills
```

This links the skill into it as a symbolic link, so Claude Code loads the copy in `SKILLS`:

```sh
ln -s "$DEVSKILLS/cli-design" ~/.claude/skills/cli-design
```

This makes Codex's personal skills folder, `~/.agents/skills`, and changes nothing if it already exists:

```sh
mkdir -p ~/.agents/skills
```

This links the skill into it the same way, so Codex loads the same copy:

```sh
ln -s "$DEVSKILLS/cli-design" ~/.agents/skills/cli-design
```

</details>

## Supported agents

This is a standard [Agent Skills](https://agentskills.io/) folder. The shared copy above is linked into both folders in this table, so every agent listed can find it.

| Agent | Loads the skill from | Name for `npx skills add --agent` |
| --- | --- | --- |
| [Claude Code](https://code.claude.com/docs/en/skills) | `~/.claude/skills` | `claude-code` |
| [Codex](https://developers.openai.com/codex/skills) | `~/.agents/skills` | `codex` |
| [Google Antigravity](https://antigravity.google/docs/skills) app and CLI | `~/.agents/skills` | `antigravity-cli` |
| [GitHub Copilot](https://docs.github.com/en/copilot/concepts/agents/about-agent-skills) | `~/.agents/skills` | `github-copilot` |
| [Cursor](https://cursor.com/docs/skills) | `~/.agents/skills` | `cursor` |
| [Pi](https://pi.dev/docs/latest/skills) | `~/.agents/skills` | `pi` |
| [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness/blob/HEAD/packages/skill/skill-filesystem/README.md) | `~/.agents/skills` | none of its own; installing for `codex` fills the folder it reads |

The standalone Antigravity IDE is not in the table, because the shared copy does not reach it: it loads skills for your whole account from `~/.gemini/config/skills`. To install it there, add `--agent antigravity --global` to the quick install command.

The skill is used with Claude Code and Codex. For the other agents, the folder comes from each agent's own documentation, and the skill has not been tried in them yet.

## Use

Ask your agent about a command-line tool as usual; it loads the skill when a task matches. You can also call it by name with `/cli-design` in Claude Code or `$cli-design` in Codex.

- "What do exit codes 126, 127 and 130 mean, and which codes should my CLI avoid reusing?"
- "Should `--help` print to stdout or stderr, and what exit status should it return?"
- "When should my CLI turn off color, and how does `NO_COLOR` interact with `FORCE_COLOR`?"
- "What is the difference between `--no-input` and `--yes` for a command that deletes files?"

## What's inside

Sixteen reference pages, one per design decision, and a Spanish translation of the streams and piping page.

| Area | Pages | Covers |
| --- | ---: | --- |
| Command shape: [arguments and flags](references/arguments-and-flags.md), [option parsing](references/option-parsing-and-platforms.md), [subcommands](references/subcommands-and-command-shape.md) | 3 | Operands, flag names, defaults, required options, secret input, repeated flags, globbing, Unix and PowerShell parsing, subcommand names and word order |
| Help and discovery: [help and usage](references/help-and-usage.md), [discovery and completion](references/discovery-completion-and-docs.md) | 2 | Usage syntax, examples, help streams and exit status, typo suggestions, shell completion, man pages |
| Output: [output and formatting](references/output-and-formatting.md), [color and styling](references/color-and-styling.md), [streams and piping](references/streams-and-piping.md), [progress and feedback](references/progress-and-feedback.md) | 4 | JSON and plain-text modes, tables, paging, verbosity, `NO_COLOR` and TTY detection, Windows VT, stdout and stderr, stdin and `-`, broken pipes, progress bars and spinners |
| Errors and interaction: [errors and exit codes](references/errors-and-exit-codes.md), [prompts and confirmation](references/prompts-and-confirmation.md), [interactivity, TTY and CI](references/interactivity-tty-and-ci.md) | 3 | Actionable errors, reserved and platform-specific exit codes, confirmation for destructive actions, `--no-input`, unattended runs, signals |
| Configuration and accessibility: [configuration and precedence](references/config-env-and-precedence.md), [accessibility and i18n](references/accessibility-and-i18n.md) | 2 | Flag, environment and file precedence, config locations, secrets, screen readers, output without color, locales and display widths |
| Review and testing: [testing CLI UX](references/testing-cli-ux.md), [design review checklist](references/cli-design-review.md) | 2 | Tests for exit codes, stdout, stderr, JSON and terminal behavior, a review checklist with findings by severity |

## When agents load this skill

Use when designing, building, reviewing, or testing CLI commands, argument parsers, help, output, errors, prompts, configuration, shell completion, accessibility, or behavior in terminals, pipelines, and CI, including installer prompts on Unix and Windows/PowerShell.

## The work behind the references

The material is organized by interface decision rather than by a particular parser library. Focused references retain the Unix/POSIX and Windows/PowerShell distinctions, with examples for stream handling, output formats and error behavior.

## Contributing

Pull requests are accepted from approved contributors only. To propose a fix or a feature, first open an issue that describes the change your pull request would make, such as a guideline that is wrong or missing and the standard or documentation it should match. The maintainer reviews the issue and your GitHub account, then approves or declines. New maintainers are approved the same way. See [CONTRIBUTING](.github/CONTRIBUTING.md).

## Sources and license

Skill reference documentation is interpreted content for use in open source projects. Check against [official documentation sources](https://www.gnu.org/prep/standards/html_node/Command_002dLine-Interfaces) when dealing with defects or issues that may come up from interpreting this skill's references.

Licensed under **Apache-2.0**; see [LICENSE](LICENSE). Part of the [Agent Kaizen](https://github.com/LevyBytes/agent-kaizen) skill library.
