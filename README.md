# FiveM Script Update Skill

[![skills.sh](https://skills.sh/b/TGIANN/fivem-script-update-skill)](https://skills.sh/TGIANN/fivem-script-update-skill)

An AI agent skill that updates FiveM scripts to a new version **without losing your settings**.

You download the new version of a script, put it in a folder and tell your AI agent to update it. The agent:

1. finds your installed copy of each script and backs it up,
2. finds every change you made to it (configs, language files, editable files, admin panel data),
3. installs the new version untouched,
4. writes your changes back in the new version's format (renamed keys, settings moved to `data/*.json`, changed editable functions),
5. gives you a report: what was carried over, what was removed, what SQL to run and which resources to restart.

The agent is told not to restart your server, run SQL or touch `server.cfg`; you stay in control of those steps.

Works with any FiveM resource. Escrowed (encrypted) files are installed as they are; only the files the author left open can be carried over.

## Install

With [skills](https://skills.sh) (Node.js required), in any terminal:

```bash
npx skills add TGIANN/fivem-script-update-skill -g
```

It finds the AI agents on your computer (Claude Code, Codex, Cursor, GitHub Copilot, Gemini CLI and many more) and installs the skill for each of them. Leave out `-g` to install it only into the folder you are in, for example your server folder. Restart your agent after installing.

### Claude Code plugin

In a Claude Code session:

```text
/plugin install fivem-script-update-skill --marketplace TGIANN/fivem-script-update-skill
```

On older Claude Code versions, add the marketplace first, then install:

```text
/plugin marketplace add TGIANN/fivem-script-update-skill
/plugin install fivem-script-update-skill@tgiann-skills
```

### Manual install (Claude Code)

```bash
# Linux, macOS, Git Bash
git clone https://github.com/TGIANN/fivem-script-update-skill ~/.claude/skills/fivem-script-update-skill
```

```bat
:: Windows Command Prompt
git clone https://github.com/TGIANN/fivem-script-update-skill "%USERPROFILE%\.claude\skills\fivem-script-update-skill"
```

```powershell
# Windows PowerShell
git clone https://github.com/TGIANN/fivem-script-update-skill "$env:USERPROFILE\.claude\skills\fivem-script-update-skill"
```

### Other AI agents

Any agent that can read and write files on your server can use it: give it [`SKILL.md`](SKILL.md) as instructions before you ask for the update.

## Use

1. Stop your server (scripts with an admin panel save their data while running).
2. Download the new versions of your scripts and unzip them into one folder, for example `C:\updates`.
3. Open your AI agent in your server folder and ask:

   ```
   Update the scripts in C:\updates. Keep my settings.
   ```

4. Check the list of matched scripts the agent shows you, then let it continue.
5. Read the report, fill in any secrets it lists as left empty (webhooks, API keys), run the SQL it lists and start your server.

## Get better results

- **Keep the zip of every version you install.** With the old download the agent can tell your changes apart from the author's changes exactly. Without it, it has to guess and will ask you more questions.
- **Use git on your server folder.** Commit after every update; the history then holds every old version.
- Never paste your license key, database password or other private values from `server.cfg` into an AI chat.

## Documentation

Step-by-step guide: [How to Update Scripts with AI](https://tgiann.gitbook.io/tgiann/main/how-to-update-scripts-with-ai)

## License

MIT. Use, change and share it however you like.
