<p align="center">
  <a href="https://radarward.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Radarwardbot/radarward/main/assets/banner-dark.png">
      <img src="https://raw.githubusercontent.com/Radarwardbot/radarward/main/assets/banner-light.png" alt="Radarward: the AI agent that watches your website 24/7. Technical SEO, security, uptime, speed and AI visibility.">
    </picture>
  </a>
</p>

**Monitor. Protect. Grow.** Your 24/7 AI agent for SEO, uptime and security.

[Radarward](https://radarward.com) is a free AI website monitoring agent. The agent, **Radarwardbot**, watches technical SEO, security, uptime, speed and AI visibility, then shows you what broke, the evidence and how to fix it.

**Start here:** [Radarwardbot/radarward](https://github.com/Radarwardbot/radarward) has the documentation, roadmap and feedback.

## What it monitors

| Area | Checks |
| --- | --- |
| **Uptime** | Confirms an outage before alerting you, and tracks certificate and domain expiry |
| **Technical SEO** | Indexing blocks, titles and descriptions, broken links, redirects |
| **Security** | HTTPS, security headers such as HSTS and CSP, cookie settings (passive checks) |
| **Speed** | Mobile performance of your home page, measured with Google PageSpeed |
| **AI visibility** | AI crawler access, llms.txt, and whether AI answers mention your brand |

Radarwardbot scans only sites whose ownership is verified, and it follows robots.txt. It changes nothing without your approval.

See which brands AI recommends in five industries in the [AI Visibility Index](https://radarward.com/live-tracking#ai-index), updated weekly.

## Free to use

[Create a free account](https://radarward.com/signup). No card and no end date. The free plan includes:

| Sites | Crawl | Uptime check | AI visibility | History |
| :---: | :---: | :---: | :---: | :---: |
| 1 | 500 pages per week | Every 5 minutes | 3 questions per month | 30 days |

MCP, the read API, Google Search Console data and a public status page are free on every plan. Write access over MCP and the API, and Telegram and webhook alerts, are included on Pro and above. Bigger plans are available on request: open a ticket in the support section of your [dashboard](https://radarward.com/login), or write to [info@radarward.com](mailto:info@radarward.com).

## Repositories

| Repository | What it is |
| --- | --- |
| [radarward](https://github.com/Radarwardbot/radarward) | Documentation, roadmap and feedback |
| [radarward-cli](https://github.com/Radarwardbot/radarward-cli) | Open-source command-line tool for a one-time website check |
| [radarward-action](https://github.com/Radarwardbot/radarward-action) | GitHub Action that runs the same check after each deploy. On [GitHub Marketplace](https://github.com/marketplace/actions/radarward-site-check) |
| [radarward-mcp](https://github.com/Radarwardbot/radarward-mcp) | Tool reference and client templates for the hosted MCP server |
| [radarward-skills](https://github.com/Radarwardbot/radarward-skills) | Website check skill for Claude Code, Cursor and Codex |
| [radarward-examples](https://github.com/Radarwardbot/radarward-examples) | curl, Node.js, Python and GitHub Actions examples for the free check API |
| [awesome-website-monitoring](https://github.com/Radarwardbot/awesome-website-monitoring) | Curated tools for uptime, technical SEO, security and AI search |

Connect Claude, Cursor or another assistant to the remote MCP server and sign in with your Radarward account; no key needed:

```text
https://radarward.com/api/mcp
```

[Add to Cursor](https://cursor.com/en/install-mcp?name=radarward&config=eyJ1cmwiOiJodHRwczovL3JhZGFyd2FyZC5jb20vYXBpL21jcCJ9) · [Get started in 2 minutes](https://radarward.com/api-docs#quickstart)

Check a site from your terminal, with no account or API key:

```bash
npx --allow-git=root github:Radarwardbot/radarward-cli check example.com
```

With npm 11 or older, leave out `--allow-git=root`.

## Links

[Website](https://radarward.com) · [About](https://radarward.com/about) · [AI Visibility Index](https://radarward.com/live-tracking#ai-index) · [Free tools](https://radarward.com/tools) · [API documentation](https://radarward.com/api-docs) · [Status](https://radarward.com/status) · [X: @radarwardbot](https://x.com/radarwardbot) · [Instagram: @radarward](https://www.instagram.com/radarward) · [info@radarward.com](mailto:info@radarward.com)
