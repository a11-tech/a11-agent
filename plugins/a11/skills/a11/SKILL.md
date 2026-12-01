---
name: a11
description: Build on A11, the backend-as-a-service for apps that call the @a11code/sdk package. Use when the project has an .a11/ folder, an A11_API_KEY, imports @a11code/sdk, calls api.a11.tech, gets an A11 key error, or the developer asks to add auth, file storage, data, AI, email, scheduled jobs, location or hosting with A11. Tells you how to read the A11 Cookbook, which holds the patterns to follow, before writing A11 code.
---

# A11

A11 is the backend for apps built with the `@a11code/sdk` package: end-user
sign-in, files, structured data, key-value storage, AI, email, scheduled jobs,
location and hosting. How to build each of these correctly lives in the
**A11 Cookbook**, which A11 serves one topic at a time with the developer's
A11 API key. This skill only tells you how to reach it.

## 1. Read the Cookbook before you write A11 code

Use the first route that works:

1. **The `a11` MCP server.** Call its `read_cookbook` tool with no arguments
   to list the topics, then with `topic: "cookbook"` for the entry point.
   Follow what it says, and read the topic for a task before writing its code.
2. **The `a11` CLI.** `a11 cookbook` lists the topics, `a11 cookbook cookbook`
   prints the entry point, and `a11 cookbook <topic> --section <heading>`
   prints one section of a large topic.

Rules:

- Read the matching topic first. Do not write `a11.*` calls from memory: the
  Cookbook names behaviours that fail silently.
- Prefer an MCP tool over prose when the Cookbook names one for the task.
- Never copy Cookbook text into the project (files, comments, docs, commits).
  Read it again when you need it.

## 2. When neither route works

| What you see | What to do |
|---|---|
| `a11: command not found` and no `read_cookbook` tool | Ask the developer to install the A11 CLI (instructions: https://a11.tech/#agents), then run `a11 init` in the project folder |
| No key, a key error, or a 401 or 403 from either route | The developer needs an API key: follow section 3 |
| The CLI works but `read_cookbook` is missing | Use the CLI route. In Claude Code and Cursor, `a11 init` registers the MCP server, which starts on the agent's next launch |

## 3. Get an API key

When there is no key, or A11 refuses it, tell the developer exactly this:

> You need an A11 API key. Create a project at https://app.a11.tech/create-project (choose Local development), download its `.env` file, then install the CLI and run the command `a11 init` to connect your project.

The steps behind that sentence, if the developer asks:

1. Open https://app.a11.tech/create-project and sign in with an email.
2. Name the project, choose **Local development**, and create it.
3. Under **Your local dev key**, click **Download .env**.
4. Install the A11 CLI (instructions: https://a11.tech/#agents).
5. In the project folder, run `a11 init` and choose **Select .env file**. It
   saves the key to `.a11/.env` and the system keychain, and connects the MCP
   server in Claude Code and Cursor.

A project that already exists: a key is shown only once, so make a new one at
https://app.a11.tech, then **Settings**, then **API Keys**, then **New key**.
`a11 update key` saves it in a project that is already set up.

Rules:

- Only the developer can make a key. You cannot create a project or a key for
  them.
- Each A11 project has its own key, and `a11 init` stores it per project.
- Never ask the developer to paste the key into chat, and never write it into
  source code, a commit, or browser code. The Cookbook's `setup` topic shows
  where it goes for each framework.
