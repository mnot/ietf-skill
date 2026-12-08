# IETF Agent Skills

Norms for participating in [IETF](https://www.ietf.org/) and IRTF work, packaged
as [Agent Skills](https://agentskills.io/).

| Skill | What it does |
| --- | --- |
| [`ietf-contributing`](ietf-contributing/SKILL.md) | Drafting text that goes into the record under your name -- list mail, replies, GitHub issues/comments, reviews. |
| [`ietf-interpreting`](ietf-interpreting/SKILL.md) | Understanding how the IETF works; e.g., consensus, positions, draft/RFC status. |
| [`ietf-reviewing`](ietf-reviewing/SKILL.md) | Reviewing an Internet-Draft -- which question the review answers, what to look for, and why the output is findings rather than a finished review. |
| [`ietf-http`](ietf-http/SKILL.md) | Best practices for writing IETF specifications that use or extend HTTP. |
| [`ietf-new-work`](ietf-new-work/SKILL.md) | Bringing new work to the IETF -- whether it belongs there, whether to write an Internet-Draft, and whether to go to a working group, DISPATCH or a BOF. |

They describe IETF community norms as understood by their author. They aren't normative IETF
documents and carry no official standing.

All are Markdown and plain text, with no executables. `ietf-http` and `ietf-reviewing` also bundle
the RFCs they rely on, so the assistant can read them instead of recalling them.

## Dependencies

### Querying the record

**Install the [ietf-llm](https://pypi.org/project/ietf-llm/) MCP server as well.** These skills
say *how to participate*; ietf-llm gives your assistant the record itself -- the mailing list,
drafts, RFCs, GitHub issues and minutes of an effort, plus live Datatracker state. Without it, the
assistant falls back on Web searches and its own recall, and both miss things silently.

`ietf-reviewing` is built around it. An informal read works without it, but a review for the record
can't confirm that an issue was never raised in the group, so every such claim stays unverified.

The MCP server also serves these norms (as tools), but installing both does no harm.

### Checking nits

For full function, `ietf-reviewing` needs [idnits](https://github.com/ietf-tools/idnits) 3.x on
your `PATH` -- `brew install idnits`, or `npm install -g @ietf-tools/idnits`. Without it, the
skill checks nits by hand, which is slower and catches less.

## Install

You need [`git`](https://git-scm.com/). Clone the repository once:

```sh
git clone https://github.com/mnot/ietf-skill.git
cd ietf-skill
```

Then install from the clone -- with `make` (simplest; macOS / Linux) or a manual copy (any OS).

### Using `make` (macOS / Linux)

A Makefile installs into every assistant config dir you already have and keeps them in sync. It only ever copies the Markdown skill directories -- it installs no software and runs nothing else:

```sh
make            # list detected config dirs and what's installed
make install    # copy the skills into every detected dir
make update     # git pull, then refresh whatever's already installed
make uninstall  # remove them again
```

It sweeps the per-tool dirs (`~/.claude`, `~/.agents`, `~/.gemini`, `~/.cursor`, `~/.copilot`) and installs only where the tool is present.

### Manual copy (any OS)

On Windows, or to place skills yourself, copy them into your tool's skills folder:

| Tool | Skills folder |
| --- | --- |
| **Claude Code** | `~/.claude/skills/` |
| **OpenAI Codex** | `~/.agents/skills/` |
| **Gemini CLI** | `~/.gemini/skills/` |
| **GitHub Copilot / VS Code** | `~/.copilot/skills/` |
| **Cursor** | `~/.cursor/skills/` |

```sh
mkdir -p ~/.claude/skills
cp -R ietf-contributing ietf-interpreting ietf-reviewing ietf-http ietf-new-work ~/.claude/skills/
```

`~/.agents/skills/` is a vendor-neutral location that several tools (Codex, Copilot/VS Code) also read from.

### Claude Desktop

The **Code** tab shares `~/.claude/skills`, so the steps above cover it. For **Chat**/**Cowork** (and claude.ai), download each skill's zip from the [latest release](../../releases/latest) (or build them into `dist/` with `make zip`), then upload each one under **Customize → Skills → + → Upload a skill**.

**Note**: Chat (in Claude Desktop and on claude.ai) does _not_ have subagents; `ietf-reviewing` will still run there, but very slowly. Cowork and Code both have them.

### Updating

```sh
cd ietf-skill
git pull
```

Then re-run the copy command for your tool to overwrite the installed copies -- or, on macOS / Linux, `make update` does both.

## How they activate

You don't invoke these manually. Your assistant reads each skill's short description at startup and loads the full guidance on its own when your task matches -- `ietf-contributing` when you ask it to help draft a message, comment, or review that goes out under your name; `ietf-interpreting` when you ask what a group decided or whether there's consensus; `ietf-reviewing` when you ask it to review or assess a draft; `ietf-http` when the draft in front of it defines a protocol or API over HTTP; `ietf-new-work` when you ask whether or where to take an idea to the IETF.
