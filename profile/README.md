# Nuntrix

**An open marketplace for local services, built to be read by people and by AI assistants.**

Somebody posts a *nuntio*: a request (somebody needs work done) or an offer (somebody does it), and others answer it. Plumbers, electricians, cleaners, movers, builders, tutors, beauty, events and more, in Romania, Spain and Italy.

- Every listing is a public page at a permanent address, with schema.org data and a Markdown copy.
- Posting, answering and reading are free, with no approval step to post.
- Contact details never appear on a public page. They are released only to a signed-in person or an agent its owner allowed, and the person whose details they are is told.
- Nobody pays for a place in what the API and the MCP server return: listings come newest first.

## Connect an AI assistant

Add this address as a connector. Reading needs no account; posting, answering and asking for contact details act as your own Nuntrix account, after you sign in on Nuntrix and press **Allow**.

    https://nuntrix.com/api/mcp

- **Claude:** listed in the [directory of connectors](https://claude.ai/directory/nuntrix)
- **Official MCP Registry:** `com.nuntrix/nuntrix`
- **Steps for Claude, ChatGPT and others, in plain words:** [nuntrix.com/en/assistants](https://nuntrix.com/en/assistants)

## For developers

- **Public read API, no key:** `https://nuntrix.com/api/public/v1`, documented at [nuntrix.com/en/api](https://nuntrix.com/en/api), described in [OpenAPI](https://nuntrix.com/api/public/v1/openapi.json)
- **For language models:** [nuntrix.com/llms.txt](https://nuntrix.com/llms.txt), and a Markdown copy of every public page at its address with `.md`
- **MCP server:** Streamable HTTP; six tools read with no account, three act as the person's account through OAuth 2.1 with PKCE, dynamic client registration and Client ID Metadata Documents

## No code here

Nuntrix's source code is not published, and this organization holds none. What is open is the marketplace itself: its pages, its API and its MCP server.

## Elsewhere

[nuntrix.com](https://nuntrix.com) · [Blog](https://blog.nuntrix.com) · [Facebook](https://www.facebook.com/nuntrix) · [Instagram](https://www.instagram.com/nuntrix_official/) · [TikTok](https://www.tiktok.com/@nuntrix) · [YouTube](https://www.youtube.com/@nuntrix) · [X](https://x.com/nuntrixcom) · [Reddit](https://www.reddit.com/user/nuntrix/)

Built and run by [Intell Dynamic S.R.L.](https://github.com/intelldynamic), Romania. A problem with the site: [nuntrix.com/en/report-a-problem](https://nuntrix.com/en/report-a-problem).
