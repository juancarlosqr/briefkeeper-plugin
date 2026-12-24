# BriefKeeper plugin

BriefKeeper keeps your content brief in one place: who you help, what you sell, how you sound and what you never say. Your AI app reads it before it writes for you, so you explain your business once and not in every new chat.

This plugin connects your AI app to your brief and adds two skills: an interview that fills in the brief with you, and a check for your drafts.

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

## How to start

1. Add the plugin and sign in to BriefKeeper when your app asks you to.
2. Start a new chat and say: "Help me set up my content brief".

If you connected BriefKeeper before you added the plugin, remove the older connection, or you have it twice.

The steps for every app, with or without the plugin, are on [the connect page](https://briefkeeper.app/docs/connect).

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

Write to hello@briefkeeper.app.

Found a security problem? Write to the same address and please don't open a public issue.

## License

MIT.
