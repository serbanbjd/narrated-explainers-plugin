# Narrated Explainers

Turn a pull request, a document or any topic into a short set of slides that read themselves aloud. While the voice talks, the part of the slide it is about lights up and the rest fades, so you always know where to look. Most explainers end with a spoken quiz. It was made for people with ADHD and anyone who learns better by listening.

Ask for one in plain words:

- "Make a narrated explainer of how photosynthesis works for 12 year olds."
- "Explain this pull request as a narrated explainer."
- "Turn these lesson notes into a narrated explainer with a quiz, in Romanian."

## What's inside

- **Skill `narrated-explainer`**: how to plan and write an ADHD-friendly explainer (one idea per slide, narration that names what it highlights, a short quiz) and the JSON format.
- **Connector `narrated-explainers`**: the remote MCP server at `https://shtenko.com/mcp`. Its tools get the format guide, validate an explainer, publish it to your library, list and get explainers, and delete one of yours.

## What it sends, and where

- The skill runs nothing on your computer. It only tells Claude how to write the explainer.
- The connector sends the explainer Claude writes (slides, narration, quiz and any pictures in it) to `https://shtenko.com`, run by Bajtech SRL. Your conversation is not sent.
- Validating and listing need no account. Publishing and deleting ask you to sign in to Narrated Explainers (Google, GitHub or email) and to allow the connection. You can disconnect it under Connected apps in Settings.
- New explainers are open to anyone with the link unless you ask for private (only you) or public (listed in Explore).
- When someone plays an explainer, its narration is turned into speech by a text-to-speech provider.

Privacy: https://shtenko.com/privacy · Terms: https://shtenko.com/terms · Help: https://shtenko.com/support · Setup: https://shtenko.com/connect

## Install in Claude Code

```
/plugin install narrated-explainers --marketplace serbanbjd/narrated-explainers-plugin
```

Once it's listed in Claude's plugin directory, you can also add it from there.

Or add the connector alone in Claude (Settings, Connectors) with the address `https://shtenko.com/mcp`.
