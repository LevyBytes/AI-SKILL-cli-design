# CLI Design Agent Skill

![CLI Design agent skill: Commands + Help, Output + Errors, Terminals + CI](.github/readme-banner.svg)

Command-line interface design guidance for Unix and Windows, structured as 16 reference pages for AI coding agents. Scripts will be added as they are developed or contributed.

## Scope

This skill covers arguments and flags, help text, output and streams, errors and exit codes, prompts, color, configuration, accessibility and testing for command-line tools used by people, scripts and CI jobs. Unix/POSIX shells and Windows/PowerShell are covered side by side.

## Skill Contents

Each reference page covers one design decision. The streams and piping page also has a Spanish translation.

| Area | Pages | Covers |
| --- | ---: | --- |
| Command shape: [arguments and flags](references/arguments-and-flags.md), [option parsing](references/option-parsing-and-platforms.md), [subcommands](references/subcommands-and-command-shape.md) | 3 | Operands, flag names, defaults, required options, secret input, repeated flags, globbing, Unix and PowerShell parsing, subcommand names and word order |
| Help and discovery: [help and usage](references/help-and-usage.md), [discovery and completion](references/discovery-completion-and-docs.md) | 2 | Usage syntax, examples, help streams and exit status, typo suggestions, shell completion, man pages |
| Output: [output and formatting](references/output-and-formatting.md), [color and styling](references/color-and-styling.md), [streams and piping](references/streams-and-piping.md), [progress and feedback](references/progress-and-feedback.md) | 4 | JSON and plain-text modes, tables, paging, verbosity, `NO_COLOR` and TTY detection, Windows VT, stdout and stderr, stdin and `-`, broken pipes, progress bars and spinners |
| Errors and interaction: [errors and exit codes](references/errors-and-exit-codes.md), [prompts and confirmation](references/prompts-and-confirmation.md), [interactivity, TTY and CI](references/interactivity-tty-and-ci.md) | 3 | Actionable errors, reserved and platform-specific exit codes, confirmation for destructive actions, `--no-input`, unattended runs, signals |
| Configuration and accessibility: [configuration and precedence](references/config-env-and-precedence.md), [accessibility and i18n](references/accessibility-and-i18n.md) | 2 | Flag, environment and file precedence, config locations, secrets, screen readers, output without color, locales and display widths |
| Review and testing: [testing CLI UX](references/testing-cli-ux.md), [design review checklist](references/cli-design-review.md) | 2 | Tests for exit codes, stdout, stderr, JSON and terminal behavior, a review checklist with findings by severity |

## Example Queries

- "What do exit codes 126, 127 and 130 mean, and which codes should my CLI avoid reusing?"
- "Should `--help` print to stdout or stderr, and what exit status should it return?"
- "When should my CLI turn off color, and how does `NO_COLOR` interact with `FORCE_COLOR`?"
- "What is the difference between `--no-input` and `--yes` for a command that deletes files?"

The skill loads automatically when a request matches its scope. It can also be called by name: `/cli-design` in Claude Code, `$cli-design` in Codex.

## Installation

### Installation with npx

**Requirements:** [Node.js](https://nodejs.org/en/download) 22.20 or later, and [Git](https://git-scm.com/downloads).

```sh
npx skills add LevyBytes/AI-SKILL-cli-design
```

The [skills CLI](https://github.com/vercel-labs/skills) prompts for the agents and for project or account installation. It sends anonymous usage data to [skills.sh](https://www.skills.sh/). Set `DISABLE_TELEMETRY=1` to disable this.

### Shared Installation

One copy of the skill is stored in a central folder and linked into each agent's skills folder, so all agents and projects use the same copy.

Links also enable and disable skills on demand, so context is optimized for each task. Agents load the name and description of every linked skill into context; linking the skills a task needs keeps that context focused.

- **Enable:** link the skill into an agent's skills folder. In Claude Code and Codex, a link in a project's `.claude/skills` or `.agents/skills` folder enables it for that project.
- **Disable:** remove the link. The skill stays in the central folder, ready to be linked again.

The examples use `D:\SKILLS` on Windows and `~/SKILLS` on Linux, stored in the environment variable `$env:SKILLS` (`$SKILLS` on Linux). Any folder and variable name can be used.

A scripted installation is available from my [skill-drafting](https://github.com/LevyBytes/AI-skill-drafting) skill, which holds agent skills to a higher standard than the [Agent Skills specification](https://agentskills.io/specification) and links one copy to all your agents to save storage space and share improvements. One command saves the variable, creates the folders, clones the skill and links it into `~/.claude/skills` and `~/.agents/skills`. A second command links it for Google Antigravity. `--skills-root` sets the folder and `--variable` sets the variable name.

<details>
<summary>Windows directions - expand for commands</summary>

#### Scripted Installation

**Requirements:** Python 3.12 or later, and Git.

1. Download [`install_skill.py`](https://github.com/LevyBytes/AI-skill-drafting/blob/HEAD/scripts/install_skill.py):

   ```powershell
   Invoke-WebRequest -UseBasicParsing -Uri "https://raw.githubusercontent.com/LevyBytes/AI-skill-drafting/HEAD/scripts/install_skill.py" -OutFile install_skill.py
   ```

2. Preview the plan:

   ```powershell
   python install_skill.py --repository https://github.com/LevyBytes/AI-SKILL-cli-design --skills-root "D:\SKILLS" --variable SKILLS
   ```

3. Install the skill:

   ```powershell
   python install_skill.py --repository https://github.com/LevyBytes/AI-SKILL-cli-design --skills-root "D:\SKILLS" --variable SKILLS --apply
   ```

4. Link the skill for Google Antigravity:

   ```powershell
   python install_skill.py --repository https://github.com/LevyBytes/AI-SKILL-cli-design --skills-root "D:\SKILLS" --variable SKILLS --into "$HOME\.gemini\config\skills" --apply
   ```

5. Open a new terminal to load `SKILLS`.

#### Manual Installation

**Requirements:** Git.

1. Save `SKILLS` for the Windows account:

   ```powershell
   setx SKILLS "D:\SKILLS"
   ```

2. Set `SKILLS` in the current terminal:

   ```powershell
   $env:SKILLS = "D:\SKILLS"
   ```

3. Create the `SKILLS` folder:

   ```powershell
   New-Item -ItemType Directory -Force -Path $env:SKILLS
   ```

4. Clone the skill:

   ```powershell
   git clone https://github.com/LevyBytes/AI-SKILL-cli-design "$env:SKILLS\cli-design"
   ```

5. Create the Claude Code skills folder:

   ```powershell
   New-Item -ItemType Directory -Force -Path "$HOME\.claude\skills"
   ```

6. Link the skill for Claude Code:

   ```powershell
   New-Item -ItemType Junction -Path "$HOME\.claude\skills\cli-design" -Target "$env:SKILLS\cli-design"
   ```

7. Create the skills folder shared by the other agents:

   ```powershell
   New-Item -ItemType Directory -Force -Path "$HOME\.agents\skills"
   ```

8. Link the skill for the other agents:

   ```powershell
   New-Item -ItemType Junction -Path "$HOME\.agents\skills\cli-design" -Target "$env:SKILLS\cli-design"
   ```

9. Create the Google Antigravity skills folder:

   ```powershell
   New-Item -ItemType Directory -Force -Path "$HOME\.gemini\config\skills"
   ```

10. Link the skill for Google Antigravity:

    ```powershell
    New-Item -ItemType Junction -Path "$HOME\.gemini\config\skills\cli-design" -Target "$env:SKILLS\cli-design"
    ```

#### Enabling and Disabling the Skill

- Disable the skill in Claude Code:

  ```powershell
  (Get-Item "$HOME\.claude\skills\cli-design").Delete()
  ```

- Disable the skill in the other agents:

  ```powershell
  (Get-Item "$HOME\.agents\skills\cli-design").Delete()
  ```

- Disable the skill in Google Antigravity:

  ```powershell
  (Get-Item "$HOME\.gemini\config\skills\cli-design").Delete()
  ```

- Enable the skill again with the link commands in steps 6, 8 and 10 of Manual Installation.

</details>

<details>
<summary>Linux directions - expand for commands</summary>

#### Scripted Installation

**Requirements:** Python 3.12 or later, and Git.

1. Download [`install_skill.py`](https://github.com/LevyBytes/AI-skill-drafting/blob/HEAD/scripts/install_skill.py):

   ```sh
   curl -fsSLO https://raw.githubusercontent.com/LevyBytes/AI-skill-drafting/HEAD/scripts/install_skill.py
   ```

2. Preview the plan:

   ```sh
   python3 install_skill.py --repository https://github.com/LevyBytes/AI-SKILL-cli-design --skills-root ~/SKILLS --variable SKILLS
   ```

3. Install the skill:

   ```sh
   python3 install_skill.py --repository https://github.com/LevyBytes/AI-SKILL-cli-design --skills-root ~/SKILLS --variable SKILLS --apply
   ```

4. Link the skill for Google Antigravity:

   ```sh
   python3 install_skill.py --repository https://github.com/LevyBytes/AI-SKILL-cli-design --skills-root ~/SKILLS --variable SKILLS --into ~/.gemini/config/skills --apply
   ```

5. Open a new terminal to load `SKILLS`.

#### Manual Installation

**Requirements:** Git.

1. Save `SKILLS` in `~/.bashrc`:

   ```sh
   echo 'export SKILLS="$HOME/SKILLS"' >> ~/.bashrc
   ```

2. Set `SKILLS` in the current terminal:

   ```sh
   export SKILLS="$HOME/SKILLS"
   ```

3. Create the `SKILLS` folder:

   ```sh
   mkdir -p "$SKILLS"
   ```

4. Clone the skill:

   ```sh
   git clone https://github.com/LevyBytes/AI-SKILL-cli-design "$SKILLS/cli-design"
   ```

5. Create the Claude Code skills folder:

   ```sh
   mkdir -p ~/.claude/skills
   ```

6. Link the skill for Claude Code:

   ```sh
   ln -s "$SKILLS/cli-design" ~/.claude/skills/cli-design
   ```

7. Create the skills folder shared by the other agents:

   ```sh
   mkdir -p ~/.agents/skills
   ```

8. Link the skill for the other agents:

   ```sh
   ln -s "$SKILLS/cli-design" ~/.agents/skills/cli-design
   ```

9. Create the Google Antigravity skills folder:

   ```sh
   mkdir -p ~/.gemini/config/skills
   ```

10. Link the skill for Google Antigravity:

    ```sh
    ln -s "$SKILLS/cli-design" ~/.gemini/config/skills/cli-design
    ```

#### Enabling and Disabling the Skill

- Disable the skill in Claude Code:

  ```sh
  rm ~/.claude/skills/cli-design
  ```

- Disable the skill in the other agents:

  ```sh
  rm ~/.agents/skills/cli-design
  ```

- Disable the skill in Google Antigravity:

  ```sh
  rm ~/.gemini/config/skills/cli-design
  ```

- Enable the skill again with the link commands in steps 6, 8 and 10 of Manual Installation.

</details>

## Supported Agents

| Agent | Skills folder |
| --- | --- |
| [Claude Code](https://code.claude.com/docs/en/skills) | `~/.claude/skills` |
| [Codex](https://developers.openai.com/codex/skills) | `~/.agents/skills` |
| [Google Antigravity](https://antigravity.google/docs/skills) | `~/.gemini/config/skills` |
| [GitHub Copilot](https://docs.github.com/en/copilot/concepts/agents/about-agent-skills) | `~/.agents/skills` |
| [Grok Build](https://docs.grok.com/build/agents-window/skills) (formerly Cursor) | `~/.agents/skills` |
| [Pi](https://pi.dev/docs/latest/skills) | `~/.agents/skills` |
| [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness/blob/HEAD/packages/skill/skill-filesystem/README.md) | `~/.agents/skills` |

## Skill Conformance

This skill meets the [Agent Skills specification](https://agentskills.io/specification), the open standard originally developed by Anthropic, and exceeds its format requirements.

## Contributing

Pull requests are accepted from approved contributors. Open an issue that describes the proposed change; the maintainer reviews the issue and the GitHub account before approval. See [CONTRIBUTING](.github/CONTRIBUTING.md). This is to deal with the unsolicited advertisements and bot spam that now permeate the GitHub community.

## Sources and License

The reference pages are interpreted from public command-line conventions, including the [GNU Coding Standards](https://www.gnu.org/prep/standards/html_node/Command_002dLine-Interfaces). Report errors by opening an issue.

CLI Design Agent Skill is dual-licensed under [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE), at your option.
Copyright (c) 2026 David Levy (LevyBytes) and the CLI Design Agent Skill contributors. Required notices are in [NOTICE](NOTICE).

This skill is part of my [Agent Kaizen](https://github.com/LevyBytes/agent-kaizen) skill library, which supports my [SAVMI](https://github.com/LevyBytes/agent-kaizen/blob/HEAD/docs/KAIZEN_SYSTEM.md) framework.
