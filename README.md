# Vibeking for Claude

[Vibeking](https://vibekingdevelopment.com) monitors websites for technical health, SEO and visibility in AI answers (ChatGPT, Claude, Gemini, Perplexity, Google AI Mode) and turns every finding into a fix task with a fixed price.

This plugin contains:

- **The Vibeking MCP server** (`https://vibekingdevelopment.com/mcp`, OAuth), the same connector as the Vibeking listing in the Claude directory. After you sign in with your own Vibeking account, Claude can read your sites, issues, tasks, rankings, AI visibility and monthly reports, order catalogue fixes, and propose changes that you approve in Vibeking. Signed-in users can also load four more Vibeking skills through the connector: fix session, client report, AI visibility and portfolio triage.
- **The skill `vibeking-lovable-cursor-fix`**: fix one finding at a time in a website you build yourself with Lovable, Cursor, Claude Code or another AI coding tool, and check the result in your own local build. It also works without an account, with a finding you paste from the free quick check at https://vibekingdevelopment.com/en/seo-check.

## What it runs and sends

- The plugin runs no local code, scripts or hooks and installs nothing on your computer.
- The skill only changes files in your own project, after you agree, and does not fetch pages from the internet.
- The only service the plugin connects to is the Vibeking MCP server above. Data goes there only when you use a Vibeking tool, and only for the organizations your Vibeking account belongs to. Write tools need a paid Vibeking plan; without one the connector is read only with a monthly call limit.
- Vibeking does not store your conversations with Claude. Privacy: https://vibekingdevelopment.com/en/privacy

## Documentation

https://vibekingdevelopment.com/en/claude-code

## Support

info@vibekingdevelopment.com

## License

MIT
