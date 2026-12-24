# Claude SEO Skills for AI Visibility

Free SKILL.md files that help your business get recommended by ChatGPT and Google AI. They work in Claude Code, the Claude app, Codex (ChatGPT), Cursor, Grok and other AI agents. MIT license.

Each skill finds where AI assistants name your competitors instead of you, and writes the drafts that fix it: articles, page updates and replies. The skills never post, send or publish anything.

## The skills

| Skill | What it does | Works without an account | Guide |
|---|---|---|---|
| [talkgenai-longtail-loop](talkgenai-longtail-loop/SKILL.md) | A weekly loop: find the narrow buyer questions where ChatGPT names others, write draft articles for them, and draft replies for the places the AI cites. | Partly | [Guide](https://talkgen.ai/gh/long-tail-ai-visibility-loop) |
| [reddit-threads-ai-cites](reddit-threads-ai-cites/SKILL.md) | Find the Reddit threads ChatGPT and Google AI cite for your buyer questions, rank them, and draft a reply for each one. You post by hand. | Partly | [Guide](https://talkgen.ai/gh/reddit-threads-ai-cites) |
| [chatgpt-competitor-check](chatgpt-competitor-check/SKILL.md) | See who ChatGPT and Google AI recommend instead of you, question by question, and turn the gaps into article ideas in your content plan. | Partly | [Guide](https://talkgen.ai/gh/chatgpt-competitor-check) |

New skills are added over time. Star or watch this repo to get them, and see the [CHANGELOG](CHANGELOG.md).

## Lite mode and full mode

| | Lite mode | Full mode |
|---|---|---|
| Account | None | Free [TalkGenAI](https://talkgen.ai/gh/home) account |
| AI answers | Web search, or ChatGPT answers you paste in | Real ChatGPT, Google AI Overviews and Google AI Mode answers, saved and checked again every week |
| Output | A table and drafts in the chat | Drafts saved to your content plan and your CMS |
| Cost | Free | Some steps use credits. The skill always asks first |

Full mode uses the TalkGenAI MCP server. Connect it here: **[talkgen.ai/connect-agent](https://talkgen.ai/gh/connect)**

## The MCP server

The TalkGenAI MCP server lets Claude and other AI agents write SEO articles and publish them to WordPress, Webflow, Shopify, Wix and Framer, as drafts by default. It is hosted, so there is nothing to install.

```bash
claude mcp add --transport http talkgenai https://app.talkgen.ai/mcp
```

More: [TalkGenAI/wordpress-seo-mcp](https://github.com/TalkGenAI/wordpress-seo-mcp)

## Install

### Use these skills with Claude Code
Copy a skill folder into `~/.claude/skills/` (for you) or `.claude/skills/` in a project (for your team).

```bash
git clone https://github.com/TalkGenAI/claude-seo-skills
cp -r claude-seo-skills/talkgenai-longtail-loop ~/.claude/skills/
```

### Use these skills in the Claude app
Zip the skill folder (the folder, not only the file) and upload it as a skill. See [Anthropic's steps](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

### Use these skills with ChatGPT and Codex
Codex reads SKILL.md files: put the folder where Codex reads skills. In ChatGPT, paste the SKILL.md text as the instructions of a project or a custom GPT.

### Use these skills with Cursor
Put the folder where Cursor reads skills, or paste the SKILL.md text as a rule.

### Use these skills with Grok and other agents
Paste the SKILL.md text as the agent's instructions. Full mode needs an agent that can connect to an MCP server.

Then ask your agent in plain words, for example: "does ChatGPT recommend my competitors?"

## About TalkGenAI

[TalkGenAI](https://talkgen.ai/gh/home) shows who ChatGPT and Google AI recommend instead of you, for the questions your buyers ask. Then it writes the articles that close the gap and saves them to your website as drafts, in your brand voice. You can run it from the web app or from your own AI agent through the MCP server.

Try one question for free, with no signup: **[AI visibility checker](https://talkgen.ai/gh/checker)**

## FAQ

**What is a Claude skill?**
A skill is a folder with a SKILL.md file. The file has a short name and description at the top and step-by-step instructions below. Claude reads the description, and when your request matches it, Claude loads the instructions and follows them.

**Do these skills work in ChatGPT, Codex or Cursor?**
Yes. Codex and Cursor read SKILL.md files too. In ChatGPT or any other agent, paste the file as the agent's instructions. The full mode needs an agent that can connect to an MCP server.

**Are the skills free?**
Yes. The skill files are free to copy, change and share. The lite mode needs no account. The full mode uses a TalkGenAI account, and some steps use credits. The skill always asks before it spends credits.

**Do the skills post or publish anything on their own?**
No. They only write drafts. Articles are saved as drafts, and replies and emails are shown to you. You read, publish, post and send everything yourself.

**Do I need a TalkGenAI account?**
Not for the lite mode, which uses web search and answers you paste in. For real ChatGPT and Google AI answers and for drafts on your own site, connect the TalkGenAI MCP server with a free account.

## More skills

All TalkGenAI skills, step-by-step guides and a list of other free SEO and marketing skills: **[talkgen.ai/skills](https://talkgen.ai/gh/hub)**

## License

MIT. Copy, change and share the skills. Made by [TalkGenAI](https://talkgen.ai/gh/home).
