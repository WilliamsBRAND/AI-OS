# Start here — AI Workspace Starter Kit

**Start here:** [ChatGPT setup (no coding)](CHATGPT-SETUP.md) · [Claude Code / Codex setup](workspace/SETUP-PROMPT.md) · [Eight workspace components](workspace/README.md)

Adapted by Tomide Williams from Nate Herk's AIS-OS. No coding experience is required to follow the guide, but you need access to Claude Code or Codex.

1. Download the repository using Code > Download ZIP, extract it into a private local folder, or clone it with Git.
2. Open that folder in Claude Code or Codex. Follow your tool's official installation instructions if needed.
3. Run /onboard in Claude Code or select $onboard in Codex. Answer the questions using your own information.
4. Pick a starter pack in [starter-packs](starter-packs/README.md). Ask your assistant to adapt it to your work and link the files it creates using the existing link skill.
5. Try a real task using [the prompt library](prompts/README.md).
6. Review the output, correct mistakes, and save useful decisions in decisions/log.md.
7. Run the audit skill after setup and weekly thereafter.

Keep your personal workspace private. Never commit credentials, customer data or confidential documents to this public repository. Review git status before pushing. Connect tools with the minimum permissions needed; approve external actions yourself. A local folder does not automatically grant access to email, calendars or other apps.

Official setup: [Claude Code](https://code.claude.com/docs/en/overview) | [Codex](https://developers.openai.com/codex/)

For the original architecture and all six skills, see [the original guide](UPSTREAM-README.md).

## Build your own workspace

Open [the eight-part workspace kit](workspace/README.md). Start with personal context and instructions, then add knowledge and projects. Choose a template and test a repeated task before adding integrations or automation. Try the [LinkedIn example](workspace/examples/linkedin/README.md) as your first exercise.
