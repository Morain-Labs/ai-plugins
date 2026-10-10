# ai-plugins

My plugins, mods and skills for AI coding agents. Built for Claude Code first.

## Built for

Everything here targets Claude Code unless its row says otherwise.

Skills use the shared SKILL.md format. They may work in Codex or other agents, but they may need tweaks.

Mods use Claude Code hooks. They only run in Claude Code.

## Install

In Claude Code, add this repo as a marketplace:

```
/plugin marketplace add Morain-Labs/ai-plugins
```

Then install the plugin you want:

```
/plugin install <name>@morain-labs
```

## What's here

| Plugin | What it is (mod, skills, agent, command) | Built for | Origin (own, or based on X by Y with link) | License |
|---|---|---|---|---|
| | | | | |

## Credit

Some of this work is based on someone else's. A tweaked plugin keeps the original LICENSE file in its folder. Its README names the original author and links to the original at the top.

Work with no license is not republished here.

## License

MIT, see LICENSE. A plugin folder with its own LICENSE file follows that one instead.

## Layout

```
.claude-plugin/marketplace.json   the index Claude Code installs from
plugins/<name>/                    one folder per plugin
```
