# AI One Free GEO Check — Claude plugin

Checks whether search engines and AI assistants can read the basics of an organization's website:
who it is, what it offers, where it works and how to reach it. It works for local businesses,
mid-sized companies and large or multinational organizations. The check reads public pages
(up to 16, 24 or 32 depending on the organization's size), runs a fixed set of checks, and Claude explains the
3 most important findings with their evidence, plus counts of the rest by area.

## What is in this plugin

- `.mcp.json`: the address of AI One's hosted Free GEO Check server (remote MCP, no sign-in).
- `skills/free-geo-check/SKILL.md`: how Claude gathers the inputs, runs the check and explains it.
- `commands/geo-check.md`: the `/geo-check <website>` shortcut.

The checks run on AI One's server. This plugin contains no audit code.

## What it does not do

No overall score, no ranking or traffic prediction, no changes to the website, no AI model judging
the site. Step-by-step fixes, retesting and before-and-after comparisons are part of AI One's paid
full audit, which is not included.

## How to use it

Ask Claude, for example, "Run a free GEO check on https://example.com for Example Bakery", or use
`/geo-check https://example.com "Example Bakery" small`. Only check a website you own or are working
on with the owner's permission. The same website can be checked once every 10 minutes.

## What it sends and keeps

The website address and the business details you give (name and, if given, industry, service area,
services, customer questions, site type and size) are sent to AI One's server at
`geo.aioneinnovations.com`. The server reads the site's robots.txt, sitemap, llms.txt and up to 32 of
its public pages. It also checks whether a few more of the site's links, the other spellings of its
address and one address that should not exist answer as they should, and whether up to 10 links to
other websites still work; it keeps only how they answered. It keeps the report, the details you gave
and its copies of the pages and files it read for 30 days, and uses the connection's network address to
apply daily limits. Nothing else from your conversation is sent, and the plugin runs no code on your
computer.

## Privacy and support

- How to use it: https://aioneinnovations.com/free-geo-check/
- Privacy policy: https://aioneinnovations.com/privacy/#free-geo-check
- Support: support@aioneinnovations.com
- Website: https://aioneinnovations.com

## License

The files in this plugin are licensed under the Apache License 2.0 (see `LICENSE` and `NOTICE`).
The audit engine and the server the plugin connects to are not part of the plugin and are not covered
by this license. "AI One" and the AI One logo are trademarks of AI ONE INNOVATIONS INC.
