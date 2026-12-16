# Northwest Registered Agent plugin for Grok

Form and manage your business from Grok: business formation, registered agent service, state filings and compliance deadlines, plus a business domain, email, and phone number — all through your [Northwest Registered Agent](https://www.northwestregisteredagent.com) account.

## Install

From a terminal:

```
grok plugin marketplace add Northwest-Registered-Agent/nwra-grok-plugin
grok plugin install nwra --trust
```

Then sign in: run `/mcps` to open the MCP Servers tab, select the `nwra` server, and log in with your Northwest account in the browser window that opens.

## Commands

| Command | What it does |
| --- | --- |
| `/nwra:status` | Overview of your companies, open orders, and anything needing attention |
| `/nwra:form-business [name] [state] [type]` | Start forming an LLC, corporation, or other entity |
| `/nwra:filings [company]` | Upcoming and overdue state filings and compliance deadlines |
| `/nwra:setup-identity [company or domain]` | Set up a business domain, email, and phone number |

You can also just ask in plain language ("when is my Oregon annual report due?"). The `nwra-business-services` skill holds the shared rules, and area skills (`nwra-account-companies`, `nwra-business-formation`, `nwra-filings-compliance`, `nwra-cart-billing`, `nwra-documents-mail`, `nwra-domains`, `nwra-email`, `nwra-phone`, `nwra-vehicle-registration`) cover each group of tools. Grok always shows you a summary and waits for your confirmation before submitting a filing or placing an order.

## Update

```
grok plugin marketplace update nwra-plugins
grok plugin update nwra
```

## Development

```
.grok-plugin/marketplace.json              # marketplace catalog (read by `marketplace add`)
plugins/nwra/
  .grok-plugin/plugin.json                 # plugin manifest
  .mcp.json                                # NWRA MCP server (HTTP + OAuth, client id `mcp-connector`)
  commands/                                # slash commands (/nwra:<file-name>)
  skills/nwra-business-services/SKILL.md   # shared rules + router to the area skills
  skills/nwra-*/SKILL.md                   # one skill per tool area (domains, email, phone, ...)
```

Test locally without publishing:

```
grok plugin install ./plugins/nwra --trust
```

Validate before pushing:

```
grok plugin validate .
grok plugin validate plugins/nwra
./scripts/check-submission.sh
```

CI ([.github/workflows/validate.yml](.github/workflows/validate.yml)) runs on every push and pull request: it checks that the manifests are valid JSON, that `version` matches in `plugin.json` and `marketplace.json`, and runs `./scripts/check-submission.sh`.

### Releasing

Bump `version` in both `plugins/nwra/.grok-plugin/plugin.json` and `.grok-plugin/marketplace.json`, then:

```
grok plugin validate .
grok plugin tag plugins/nwra --push
```
