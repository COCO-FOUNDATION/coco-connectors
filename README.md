# Coco

<img src="./assets/coco.png" width="84" alt="Coco">

Find organizations with a reason to talk to you. Search open tenders, remote jobs and requests for product recommendations from your AI assistant. Check each signal against the original source before you reach out.

## Try a first search

> Find three companies hiring for marketing automation in the last 30 days. Give me the role, date and original listing for each. What should I verify before contacting them?

> Show open tenders for software services. Include the buyer and deadline. Skip notices with a deadline in the past.

> Find recent Ask HN requests for hosting recommendations. Link the discussions.

## Connect your assistant

Coco runs a remote Streamable HTTP MCP server. Use the following server URL in a client that accepts a remote MCP connection.

```text
https://cocoagent.co/v1/mcp
```

| Assistant | Setup |
| --- | --- |
| [Gemini CLI](https://geminicli.com/docs/extensions/) | Install from this repository with the command below. This extension enables the three public tools. |
| [Gemini web and mobile](https://support.google.com/gemini/answer/17209137) | Eligible personal accounts can add custom MCP apps in Connected Apps on the web. Company sign-in for Gemini is pending. |
| [Grok Bot](https://docs.grok.com/grok-bot/computer-and-apps) | Open Connect apps, add a custom connector, select Remote HTTPS, name it Coco and enter the server URL. |
| [Grok](https://docs.grok.com/grok/connectors) | In Connectors, select New Connector, then Custom, and enter the URL. |
| [Grok Build](https://docs.grok.com/build/agents-window/reference/plugins) | The Grok Build manifest and HTTP configuration connect to the same public Coco server. |
| [Claude](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp) | Add the URL as a custom remote connector. If you already added Coco, refresh its tools list. |
| [VS Code](https://code.visualstudio.com/docs/agent-customization/mcp-servers) | Run MCP: Add Server, select HTTP, enter the URL and name the server coco. |
| [Perplexity](https://www.perplexity.ai/changelog/what-we-shipped---march-13-2026) | Add a custom remote connector with the URL and open authentication for public research. |

```sh
gemini extensions install https://github.com/COCO-FOUNDATION/coco-connectors
```

Review requested access before installing. Use public access where offered. Availability varies by client, plan and administrator settings. These are manual setup options. Each platform controls its directory and review process.

## What you can use without a Coco account

| Tool | Use |
| --- | --- |
| `find_coco_leads` | Rank companies and opportunities across sources. Filter by topic, date and source. |
| `find_customer_requests` | Read recent requests for recommendations with discussion links. |
| `get_coco_capabilities` | Explore Coco’s integrations and examples from 75 business playbooks. |

The same server can list company tools. Those require a supported OAuth client, explicit consent and an active owner or administrator role in one Coco company. Installing this package grants no access to a company. If a host requires sign-in before a public query and cannot complete it, use another supported client. Never paste a key, token or password into a prompt or configuration file.

If the Coco consent screen has no company selector, have the company owner open **Settings → Members** in Coco and choose **Enable team invitations**. This links the workspace to Clerk. Then reconnect the Coco account in your assistant and select that company when granting access. You can complete this setup without inviting anyone.

## Sources and privacy

Use only public search terms. Coco sends the topic to the selected sources, which can include [TED](https://ted.europa.eu/), [Himalayas](https://himalayas.app/) and [Hacker News Search](https://hn.algolia.com/). Keep the original links and credit Himalayas for job listings. A hiring signal suggests a possible need. It does not establish buying intent. Public research sends no outreach.

[Explore Coco](https://cocoagent.co) · [Setup and permissions](https://cocoagent.co/coco-landing/connector.html) · [Privacy](https://cocoagent.co/privacy) · [Support](https://cocoagent.co/contact)

## License

Coco Agent Foundation licenses the connector configuration files and setup instructions under the [MIT License](LICENSE). The Coco logo, trademarks and hosted service are excluded from that license.
