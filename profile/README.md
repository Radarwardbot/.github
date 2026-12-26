# Radarwardbot

**English** · [Türkçe](https://github.com/Radarwardbot/.github/blob/main/profile/README_TR.md)

**The AI-powered monitoring and technical audit agent that works on your website 24/7.**

Radarwardbot is the autonomous agent of the [Radarward](https://radarward.com) platform. It monitors uptime, security, speed and technical SEO together. It finds problems with evidence, puts them in order of importance and writes the fix.

## What does it monitor?

| Area | Checks |
| --- | --- |
| **Uptime** | Confirms outages with consecutive checks, tracks SSL and domain expiry |
| **Security** | HTTPS, security headers such as HSTS and CSP, cookie settings (passive checks) |
| **Speed** | Mobile speed score of the homepage, measured with Google PageSpeed |
| **Technical SEO** | Indexing blocks, missing titles and descriptions, broken links, redirect errors |
| **AI visibility** | AI crawler access, llms.txt, structured data |

Radarwardbot monitors only sites whose ownership is verified, and it follows robots.txt. It changes nothing without the site owner's approval. It is not a keyword or backlink tool. The product is software that runs on its own; for those who want it, there is an optional “Bizim için düzelt” (Fix it for us) add-on carried out by our team.

New accounts start with the limits of the Temel (Basic) plan and a 7-day free trial. No card details are required.

## For developers and AI agents

| Repository | Contents |
| --- | --- |
| [radarward-skills](https://github.com/Radarwardbot/radarward-skills) | Free website check skill for Claude Code, Cursor and Codex. No key required. |
| [radarward-mcp](https://github.com/Radarwardbot/radarward-mcp) | Guide and client templates for the hosted MCP server. Read and write tools, on Pro and above. |
| [radarward-examples](https://github.com/Radarwardbot/radarward-examples) | curl, Node.js, Python and GitHub Actions examples for the free check API. |
| [radarward-check](https://github.com/Radarwardbot/radarward-check) | Free open-source command-line tool and GitHub Action for a one-time website check. No key required. |
| [awesome-website-monitoring](https://github.com/Radarwardbot/awesome-website-monitoring) | Curated list of tools and resources for technical SEO and website monitoring. |

Try it now:

```bash
npx skills add Radarwardbot/radarward-skills --skill radarward-site-check
```

## Links

[Website](https://radarward.com) · [Free tools](https://radarward.com/araclar) · [Pricing](https://radarward.com/fiyatlandirma) · [API documentation](https://radarward.com/api-belgesi) · [X: @radarwardbot](https://x.com/radarwardbot) · [Instagram: @radarward](https://www.instagram.com/radarward) · [info@radarward.com](mailto:info@radarward.com)

The website, panel and API messages are currently in Turkish.
