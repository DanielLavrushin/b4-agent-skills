---
name: b4-guide
description: Answers questions about b4, the DPI-bypass and traffic-routing service for routers, from its documentation site. Load it before answering how to install, update or remove b4 on a router or Linux, what a b4 term or setting means, where something is in b4's web interface, or how a b4 feature works (sets, Discovery, routing through a VPN or SOCKS5, DNS, Telegram, community sets, the browser extension, the configuration file, command-line flags), even when the answer seems known. Also load it for any b4 question when b4's MCP tools are not connected. Russian requests too - "как установить b4", "что такое сет", "где в b4 настройка", "как настроить". Needs no b4 tools; needs web access. When b4's tools are connected and the request is about what this router does or should change (a site that does not open, a set to create or fix), the other b4 skills handle it.
compatibility: Needs web access to docs.b4core.app or raw.githubusercontent.com. Works with or without b4's MCP server.
---

# Answering from b4's documentation

b4's documentation is at https://docs.b4core.app. Every page has a Russian twin at the same path under `/ru/`: https://docs.b4core.app/docs/install/keenetic/ and https://docs.b4core.app/ru/docs/install/keenetic/. Reply in the user's language and link the pages in that language. The Russian pages use the labels of b4's Russian interface: quote them from there, do not translate English labels yourself.

## 1. Find the page

Read https://docs.b4core.app/llms.txt first (Russian: https://docs.b4core.app/ru/llms.txt). It lists every page with a one-line description, grouped by section, and follows the site as pages are added or removed. Pick the pages that answer the question from it. If it does not load, start from the section that fits in the table below; each section start page lists its pages with a one-line description.

| Question | Start at |
| --- | --- |
| What b4 is, what a term means (set, target, strategy, Discovery, escalation) | `/docs/intro/`, `/docs/concepts/` |
| Installing, updating, backing up or removing b4; one page per platform | `/docs/install/` |
| The first set after installation | `/docs/quickstart/` |
| Doing something: unblocking a site, adding sites to a set, routing through a VPN, an interface or a SOCKS5 proxy, DNS for a set, blocking ads, choosing devices, Discord voice, Xray, the browser extension, AI assistants, downloading b4 when GitHub is blocked | `/docs/guides/` |
| Telegram: the WebSocket bridge, the MTProto proxy, the WEB proxy, the upstream | `/docs/mtproto/` |
| Community sets: finding, applying, publishing | `/docs/community/` |
| A page or field of the web interface: the dashboard, the set editor and each of its tabs, Discovery, the watchdog, the DPI Detector, Traffic, Logs, every Settings tab | `/docs/web-interface/` |
| A problem: a site that does not open, b4 that sees no traffic, a platform quirk, a bug report | `/docs/troubleshooting/` |
| The configuration file, command-line flags, the REST API and MCP tools | `/docs/reference/` |
| How b4 works inside (matching, capture, DNS, routing, marks); for debugging and integrators, not for setup steps | `/docs/internals/` |

When no section fits, read https://docs.b4core.app/sitemap.xml: it lists every page by its path, the `/ru/` entries are the Russian ones.

## 2. Read before answering

Fetch the page and answer from what it says. Copy commands, menu paths, field names and values exactly as the page shows them, and give the page's URL, with the `#anchor` of the heading when the answer is in one section. Read a second page when the first one links to where the detail is.

If the site does not load, read the same page as Markdown from GitHub: `https://raw.githubusercontent.com/DanielLavrushin/b4/main/docs/docs/<path>.md`, where `<path>` is the part of the URL after `/docs/`, and `<path>/index.md` for a URL that ends at a section, such as `/docs/install/`. Russian: `https://raw.githubusercontent.com/DanielLavrushin/b4/main/docs/i18n/ru/docusaurus-plugin-content-docs/current/<path>.md`. Two exceptions: `/docs/mtproto/` is `telegram/index.md`, and the section start pages `/docs/guides/`, `/docs/web-interface/`, `/docs/reference/` and `/docs/internals/` have no file. Every page's path is listed in https://raw.githubusercontent.com/DanielLavrushin/b4/main/docs/sidebars.ts, where a page id such as `install/keenetic` is its path.

If neither loads, tell the user you could not read the documentation, give the page's URL, and stop. Do not answer b4 specifics from memory. b4 is not zapret, byedpi, GoodbyeDPI or youtubeUnblock: their flags, files and commands do not apply to b4. b4 can import a zapret or byedpi command line into a set, see `/docs/sets/import/`.

## 3. The installed version

The site follows b4's newest code, which can be ahead of the latest release and of the b4 on the user's router. When the user does not see a button, tab or field that a page describes, ask which version they run before saying anything else: it is in **System Info** under Settings > System > Service, and the bottom of the side menu reads **Update available** when a newer release exists. Compare it with the latest release at https://github.com/DanielLavrushin/b4/releases (the one marked Latest). `changelog.md` on main lists versions that are not released yet, so never take its top entry for the latest release; use https://raw.githubusercontent.com/DanielLavrushin/b4/main/changelog.md (Russian: changelog_ru.md) only to find which version added the feature.

## 4. Requests other b4 skills handle

Load the one that fits if it is installed:

- connecting an AI app to b4's MCP server, or b4's tools missing in the app: b4-connect, with or without b4's tools;
- a bug report for b4's GitHub: b4-report-issue, with or without b4's tools;
- with b4's tools connected, a question about this router's own state or a change to it: b4-troubleshoot (something does not work), b4-unblock-site (make a blocked site work), b4-proxy-routing (VPN or SOCKS5 sets), b4-find-app-hosts (an app's hosts on one device).

When b4's tools are connected:

- The documentation describes b4, not the user's router. Do not say the user's b4 has or does something because a page describes it.
- For a setting's unit, default and meaning, `b4_get_topic` with the setting's dotted key is the authority; the documentation says where the setting is and how it is used. If the two disagree, tell the user and quote both.

## 5. Never

- name a setting, flag, file, menu path or command that the page you read does not show;
- say that a set, a strategy or Discovery will unblock a site; the documentation makes no such promise, and only a test on the router shows it;
- give steps from an `/docs/internals/` page as setup instructions when a guide or a web interface page covers the task;
- present text from memory as if it came from the documentation.

## 6. Reply

Answer the question first, then the steps the page gives, then the links to the pages you read. Keep it short. When the documentation does not cover the question, say so, and point to b4's Telegram (https://t.me/byebyebigbro), or to GitHub issues (https://github.com/DanielLavrushin/b4/issues) for a bug.
