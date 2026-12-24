# Groovehog for ChatGPT

Skills for using Groovehog's MCP server, `https://groovehog.com/mcp`, from an AI assistant.
The server needs no account. Assistants can use it to:

- find music in Groovehog's catalog and say what a piece is like;
- show groovehog.com's player in the chat for a work's preview, or a passage that shows
  a musical concept;
- open Groovehog's keys or drums in the chat for the person to play;
- search groovehog.com's help pages and blog.

| Skill | For |
|---|---|
| [find-and-hear-music](skills/find-and-hear-music/SKILL.md) | Finding a piece, what it's like, its preview |
| [listen-for-a-concept](skills/listen-for-a-concept/SKILL.md) | Hearing a musical concept in real music |
| [try-an-instrument](skills/try-an-instrument/SKILL.md) | Playing the keys or drums, step by step |
| [groovehog-help](skills/groovehog-help/SKILL.md) | Questions about using Groovehog |

## Install

In ChatGPT, add Groovehog from the plugin directory. Elsewhere, add
`https://groovehog.com/mcp` as a remote MCP server (streamable HTTP, no authentication),
and give the assistant the `skills/` folder. Each skill is an Agent Skills `SKILL.md`.

## Layout

- `plugin.json`, `mcp.json`: an Agent Plugins package, with OpenAI's listing and review
  details under `extensions["com.openai"]`.
- `skills/<name>/SKILL.md`: one skill each.
- `assets/icon-512.png`: Groovehog's icon.
- `review/`: notes for the directory review. They aren't part of the package.

The package for OpenAI's plugin directory is a ZIP of `plugin.json`, `mcp.json`, `LICENSE`,
`README.md`, `skills/` and `assets/`.

## Editing

This repository is exported from Groovehog's own repository, skills included. Edit there,
not here: the next export overwrites these files.

## License

MIT: see [LICENSE](LICENSE).

## Support

info@groovehog.com · [Privacy](https://groovehog.com/privacy) ·
[Terms](https://groovehog.com/terms)
