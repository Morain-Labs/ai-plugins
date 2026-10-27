# ai-plugins

This repo is public. It is the `morain-labs` marketplace. Anyone can read every tracked file and its history.

## What goes in

- A plugin arrives here from the private ai-lab repo, by a pull request, after a privacy check.
- New plugins never start here. They start in ai-lab and move only once they prove out.
- A plugin based on someone else's work keeps its original LICENSE file, and its README names and links the original at the top.

## The privacy check

Run it before every commit and every pull request.

1. Search every tracked file for personal paths: a Windows user folder (a drive letter, then `Users`, then a name), a Linux or macOS home folder with a real user name in it, and the name of any private workspace folder.
2. Search for personal names, family details, account names and email addresses.
3. Search for keys, tokens and anything that reads like a secret.
4. Read every hit. A path in a test fixture is still a path. Replace it with an environment variable or a temp folder.
5. Read `git log -p` for the commits you add. A path removed in a later commit is still public in the earlier one.

Nothing personal goes in this file either.

## Working here

- Bump the version in the plugin's `.claude-plugin/plugin.json` with each change. Installs cache by version, so an unbumped change never reaches anyone.
- Run the plugin's tests before each commit. Each plugin's README names its test command and the form that works.
- Read `git status` before each commit and stage exact paths only. Another session may share this checkout.
- A push needs the owner's go-ahead.
