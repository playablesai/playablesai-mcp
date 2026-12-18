# Playables.ai

Create, edit, test and publish playable ads and other interactive experiences with [Playables.ai](https://playables.ai). Describe the ad you want in plain language, give it your art and logo, play it in the conversation, and publish it as a link or as files for the ad networks.

## What the plugin contains

- **A connector** to the Playables.ai MCP server at `https://mcp.playables.ai/mcp` (Streamable HTTP).
- **A skill**, `playablesai-workflow`, which tells your AI assistant how to use the connector: which project to work in, to pass your request on to Playables.ai as you wrote it, to add your files to the project first, and to show you the ad it made or changed.

The plugin runs nothing on your computer: it has no hooks, commands or local servers.

## What you need

A Playables.ai account. Your AI client asks you to sign in to Playables.ai (OAuth) the first time it connects, and the tools then work on your organization's cloud projects. Making and changing ads uses your organization's Playables.ai credits.

## Install

Playables.ai works in AI clients that support remote MCP servers, such as Claude, ChatGPT, Codex, Claude Code and Antigravity.

- If Playables.ai is listed in your client's app, connector or plugin directory, install it from there.
- Otherwise, add `https://mcp.playables.ai/mcp` to your client as a remote MCP server (Streamable HTTP). This gives you the connector without the skill.
- In Claude Code, you can install the whole plugin, connector and skill, from this repository:

```
/plugin install playables-ai --marketplace playablesai/playablesai-mcp
```

On Claude Code versions before 2.1.275, add the marketplace first, then install:

```
/plugin marketplace add playablesai/playablesai-mcp
/plugin install playables-ai@playablesai
```

## Tools

- `list_projects`, `get_project` and `create_project` list your organization's cloud projects, show one project's latest saved version and totals, and create an empty project.
- `ask_playablesai` runs one turn of Playables.ai's own AI assistant on a project: it makes or changes the ads, checks its work and saves a new version. A turn takes minutes and uses credits. Ask it to publish an ad to get a link where it can be played.
- `prepare_upload` and `add_files` add your files (a logo, art, audio) to a project. `add_files` can also download files from public web addresses you give it.
- `add_openai_files` adds files attached in ChatGPT and Codex. Other clients don't use it.
- `test_ad` plays an ad's latest saved version in Playables.ai's ad tester, in the conversation, in clients that show MCP Apps.

## Data

The connector sends Playables.ai your requests to its assistant, the files you add, and the names and IDs of the projects you work on. Playables.ai stores each project's versions and its conversation with the assistant in your organization's cloud projects. The ad tester loads the ad's files from Playables.ai. See the [privacy policy](https://playables.ai/privacy-policy) and the [terms of service](https://playables.ai/terms-of-service).

## License

The plugin's files are under the [MIT license](LICENSE), except the Playables.ai name and logo (`assets/logo.svg`): Playables dot AI Oy keeps all rights to them, and the license gives no permission to use them.
