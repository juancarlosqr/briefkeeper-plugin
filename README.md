![BriefKeeper](.github/logo.png)

# BriefKeeper plugin

BriefKeeper keeps your content brief in one place: who you help, what you sell, how you sound and what you never say. Your AI app reads it before it writes for you, so you explain your business once and not in every new chat.

This plugin connects your AI app to your brief and adds two skills. It is made for Claude, Codex, Antigravity and Gemini CLI. Other apps can connect to BriefKeeper without it.

## What you can ask for

| Say | What happens |
| --- | --- |
| "Help me set up my content brief" | The `brief-interview` skill asks you a few questions at a time. It reads the pages and files you give it first, shows you each section, and saves it when you say yes. |
| "Add my past posts to my brief" | The same skill picks good examples from your posts, scripts or newsletters and saves them, so your AI can hear how you sound. |
| "Check this draft against my brief" | The `brief-review` skill looks for words you never use, compares voice, length and offer with your brief, and lists what to fix. |
| "What is missing in my brief?" | The same skill finds gaps and contradictions in the brief itself. |
| "Read my content brief before you write this post" | Your AI gets the brief, or only the part for the channel you name, and writes. |

## What you need

A BriefKeeper account. You can make one at [briefkeeper.app](https://briefkeeper.app) or when your app asks you to sign in. BriefKeeper is free, forever. It is in beta, so details can still change.

## Install

**Claude Code**

```bash
claude plugin marketplace add juancarlosqr/briefkeeper-plugin
claude plugin install briefkeeper@moonside
```

Start a session, run `/mcp` and sign in to `briefkeeper`. If you added the server by hand before, remove that one with `claude mcp remove briefkeeper`, or you have it twice.

**Claude on the web and on the desktop**

Open [Plugins](https://claude.ai/customize/plugins). Press Add, then "Add marketplace", and paste `https://github.com/juancarlosqr/briefkeeper-plugin`. Install BriefKeeper from the list and connect it with your account.

**Codex and the ChatGPT desktop app**

```bash
codex plugin marketplace add juancarlosqr/briefkeeper-plugin
```

Then open the Plugins Directory in the ChatGPT desktop app, choose the `moonside` marketplace, install BriefKeeper and sign in.

**Antigravity**

```bash
agy plugin install https://github.com/juancarlosqr/briefkeeper-plugin
```

**Gemini CLI**

```bash
gemini extensions install https://github.com/juancarlosqr/briefkeeper-plugin
```

**ChatGPT in the browser, Gemini, Grok, Muse, Cursor and other apps**

You can connect BriefKeeper without the plugin. The steps for each app are on [the connect page](https://briefkeeper.app/docs/connect). You get everything but the two skills.

## What data goes where

- **Your brief** is stored in your BriefKeeper account, in a database in Frankfurt, Germany. When your AI app reads it, the text becomes part of your conversation, and the company behind that app handles it under its own terms.
- **Changes** go to BriefKeeper when you ask for them. The interview shows you each section before it saves it.
- **Drafts** you ask to check are sent to BriefKeeper, compared with your brief and not stored.
- **Files and pages** you point to are opened by your AI app. BriefKeeper receives only the text of the sections you save.
- **Usage** is counted, such as which tool was called. The content of your brief and your drafts is not part of that.

Before you allow an app, BriefKeeper shows what it can do. You can remove an app's access in your BriefKeeper account at any time. The plugin itself has no code: it holds the address of the BriefKeeper server and the two skills as text files.

Read the [privacy policy](https://briefkeeper.app/privacy) and the [terms](https://briefkeeper.app/terms).

## Language

Your brief has a content language. The skills talk to you and draft in that language.

## Help

Write to [hello@briefkeeper.app](mailto:hello@briefkeeper.app).

Found a security problem? Write to the same address and please don't open a public issue.

## License

MIT. See [LICENSE](LICENSE).
