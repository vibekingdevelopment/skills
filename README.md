# Vibeking for Claude

[Vibeking](https://vibekingdevelopment.com) monitors websites for technical health, SEO and visibility in AI answers (ChatGPT, Claude, Gemini, Perplexity, Google AI Mode) and turns every finding into a fix task with a fixed price.

This plugin contains:

- **The Vibeking MCP server** (`https://vibekingdevelopment.com/mcp`, OAuth). After you sign in with your own Vibeking account, Claude can read your sites, issues, tasks, rankings, AI visibility and monthly reports, order catalogue fixes, and propose changes that you approve in Vibeking. Signed-in users also get four more skills from the server: fix session, client report, AI visibility and portfolio triage.
- **The skill `vibeking-lovable-cursor-fix`**: fix one finding at a time in a website you build yourself with Lovable, Cursor, Claude Code or another AI coding tool, then check the result. It also works without an account, with findings from the free quick check at https://vibekingdevelopment.com/en/seo-check.

## What it runs and sends

- The plugin runs no local code, scripts or hooks.
- The only service it connects to is the Vibeking MCP server above. Data goes there only when you use a Vibeking tool, and only for the organizations your Vibeking account belongs to. Write tools need a paid Vibeking plan; without one the connector is read only with a monthly call limit.
- The skill may ask Claude to fetch your own website's public pages to check a fix.
- Vibeking does not store your conversations with Claude. Privacy: https://vibekingdevelopment.com/en/privacy

## Install without the plugin

- **Claude Code**: copy `skills/vibeking-lovable-cursor-fix` to `~/.claude/skills/` (personal) or `.claude/skills/` in your project, and add the server with `claude mcp add --transport http vibeking https://vibekingdevelopment.com/mcp`.
- **Other agents that read Agent Skills** (Codex, Cursor, GitHub Copilot and others): `npx skills add vibekingdevelopment/skills`
- **Lovable**: import this repository as a workspace skill.

Setup guide: https://vibekingdevelopment.com/en/claude-code

## Support

info@vibekingdevelopment.com

## License

MIT
