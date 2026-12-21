# Alexein AI for GitHub Copilot and Kiro

Gives your coding agent your [Alexein](https://alexein.ai) memory: it searches what you have told Alexein before
answering, and saves new facts as you work, so the next session, and your other apps, pick up where this one left off.

The plugin adds one MCP server, `alexein-ai`, which reaches Alexein at `https://api.alexein.ai/v1/mcp` with the
plugin's own sign-in, a skill, `alexein-memory`, that tells the agent when to search and to save almost everything, and hooks that bring memory into each
session and save it as you work (below). It needs [Node.js](https://nodejs.org) 20 or later on your `PATH`. The full
tool list is at
[docs.alexein.ai/mcp/tools](https://docs.alexein.ai/mcp/tools).

## One memory across your AI tools

Alexein is your own memory, not Copilot's. Connect it to the other AI tools you use too (Claude, ChatGPT, Cursor,
Antigravity and more) and they all share it: a preference you mention in one, a decision you make in another, or a
detail about your project is there in Copilot the next time it matters, and the other way round. It also holds what
you chose to connect to Alexein, such as Slack, GitHub or email, so answers can come from your team's conversations
and past decisions, not only this chat.

## Install

### GitHub Copilot CLI

Run these one at a time:

```
copilot plugin marketplace add Alexein-AI/copilot-plugin
```

```
copilot plugin install alexein-ai@alexein-ai
```

### VS Code

[Install in VS Code](https://vscode.dev/redirect?url=vscode%3A%2F%2Fchat-plugin%2Finstall%3Fsource%3DAlexein-AI%252Fcopilot-plugin%26plugin%3Dalexein-ai)

Or open the Command Palette, run **Chat: Install Plugin from Source**, and enter `Alexein-AI/copilot-plugin`.

### Kiro

[Add to Kiro](https://kiro.dev/launch/mcp/add?name=alexein-ai&config=%7B%22url%22%3A%22https%3A%2F%2Fapi.alexein.ai%2Fv1%2Fmcp%22%7D)

## Sign in

The plugin signs in once, for the memory tools and the hooks together. The first time a session starts, your browser
opens Alexein's sign-in. Sign in (or create a free account at [memory.alexein.ai](https://memory.alexein.ai)) and
select **Allow**; nothing is copied or pasted. Until then the `alexein-ai` server offers one tool, `alexein_sign_in`, which opens the
sign-in again; once you allow it, the memory tools appear by themselves. The same sign-in turns on recall and saving
your sessions (below), as the sign-in page says; `ALEXEIN_CAPTURE=false` keeps recall and saves no session.
To keep the memory tools read-only (no `memory_add`), put `"tools_save": false` in `~/.config/alexein/hooks.json`
(or set `ALEXEIN_TOOLS_SAVE=false`).

Kiro's link adds the MCP server alone, which signs in through Kiro (OAuth 2.1 with dynamic client registration).

Everything saved can be seen, downloaded and erased in the Alexein app, under **My memory**. To disconnect, uninstall
the plugin, or revoke its key (**GitHub Copilot · your computer's name**, or **GitHub Copilot · signed in with a code**) under **My memory › Personal keys**; for a server
added by Kiro's link, disconnect the app in Alexein under **AI assistants**.

## Help

[docs.alexein.ai](https://docs.alexein.ai) · zainali@alexein.ai · [Privacy](https://alexein.ai/legal/privacy) ·
[Terms](https://alexein.ai/legal/terms)

## Recall and saving sessions

The plugin also adds hooks for GitHub Copilot CLI and VS Code (`com.github.copilot/hooks/hooks.json`; Kiro ignores them). Until they are signed in they only add a note on how to use the memory tools at the start of each session, and that recall is off; nothing is read or sent.

They use the same sign-in as the memory tools (above). If you leave it, it
opens again at most once a day, three times in all; after **Cancel** it never opens by itself again, and
`node <plugin>/scripts/alexein_hooks.mjs run copilot sign-in` opens it whenever you like. The key it makes is a
personal key labelled **GitHub Copilot · your computer's name** (**GitHub Copilot · signed in with a code** when it was signed in with
a code, below), listed under **My memory › Personal keys**, and kept in
the plugin's data folder (or `~/.alexein/hooks/copilot/`), readable only by you. Instead, a key of your own can go in `ALEXEIN_API_KEY` (a personal
key from **My memory › Personal keys**, **Read and write**; or `api_key` in `~/.config/alexein/hooks.json`). It is used
only once Alexein says it is a personal key: a project's key (the one your own app uses) would save your sessions
to an app user of that project. With a self-hosted `ALEXEIN_API_URL`, the sign-in opens only once
`ALEXEIN_CONSOLE_URL` names that Alexein's app.

Signed in, or with a key:

- **Profile.** Each session starts with what your memory always holds about you: how you asked to be helped,
  how you write, what you taught an assistant, and what is true now, up to about 2,000 tokens. It waits at most
  2 seconds, and it is free on every plan. `ALEXEIN_SESSION_PROFILE=0` turns it off.
- **Recall.** The first message of each session is looked up in your memory and the best matches are added as
  context, with the first tool the agent runs (Copilot's prompt hook can't add context). A later message that turns to a new topic is looked up too, with the next tool result, and a reply that ends by asking you something memory may hold is sent back once, so the agent looks first. Each adds only what bears on what was asked, at most about 600 tokens, waits at most 2.5 seconds, and counts as one retrieval on your plan.
- **Saving sessions.** What you ask and the agent's final replies are saved to your memory, with the names of files
  changed and commands run (never their contents or output), five exchanges at a time. Anything that looks like a
  password, key or token is removed first. `ALEXEIN_CAPTURE=false` keeps recall and saves nothing.

`ALEXEIN_RECALL_EVERY_PROMPT=0` turns off the lookup of later messages and `ALEXEIN_ASK_CATCH=0` the check before asking. With `ALEXEIN_RECALL_BEFORE_EDIT=1`, the first edit of a file also brings what memory holds about it (the search names the file and up to six names from the edit, never the file's contents) with that edit's result (Copilot's before-tool hook can't add context). `ALEXEIN_SIGN_IN=0` keeps the sign-in from ever opening a browser. Then, as in CI or over SSH, `run copilot sign-in` prints an address to open in a browser on any computer, and the page shows a code to give back with the command it prints; the key is labelled **GitHub Copilot · signed in with a code**. A `BROWSER` set in the environment is what opens the browser.

`node <plugin>/scripts/alexein_hooks.mjs run copilot pause` (or `resume`, `status`) turns this off and on; the
memory tools keep working while paused. The hooks and the memory tools' server are the same script as the Claude Code
plugin's
([claude-plugins](https://github.com/Alexein-AI/claude-plugins)).
