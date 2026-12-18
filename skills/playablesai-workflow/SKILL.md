---
name: playablesai-workflow
description: Use Playables.ai to create, edit, manage, test and publish playable ads and interactive experiences.
---

# Playables.ai

Treat Playables.ai as the domain expert for creative and technical implementation, feasibility, and its own runtime. Use the current MCP tool descriptions to determine how to interact with it.

For a new playable, use an existing project if the user identifies one or the conversation makes the target clear. Otherwise, create a new project.

For an edit, identify the existing project and playable. If the target is ambiguous, ask which one the user means. If the user asks for an additional variant, create it alongside the original in the same project.

Pass the user's original request to `ask_playablesai` verbatim by default. Include the target playable, relevant context, and assets as separate context when applicable. Preserve the user's intent and avoid adding unsolicited requirements. Let Playables.ai determine whether creative or technical clarification is necessary.

Import the user's files into the project before calling `ask_playablesai`. For files on disk, call `prepare_upload`, PUT each file to the URL it returns with exactly the headers given, then call `add_files`. Give files on the web straight to `add_files` as their URLs.

In OpenAI hosts (ChatGPT, Codex), import files the user attached or picked in the conversation with `add_openai_files` instead. The host fills in the files: never write a download URL or file ID yourself, and never recreate an attached file from what it shows. Other clients never call `add_openai_files`.

Name the paths the import returned in the `ask_playablesai` prompt. If the import fails, say so, and do not claim the file was used.

After creating or editing a playable, use `test_ad` to show the playable that was created or changed.

Never substitute a host-generated implementation for a requested Playables.ai result. Do not claim successful creation, validation, or testing beyond what the tool results establish.

After an interrupted or timed-out request, check the project status before retrying to avoid duplicate work.

