# mnemo-client
M.N.E.M.O. API public client library to communicate with Mnemo API 

The full API reference, with a Try it for every call and written guides, is in the [developer guide](https://panaxon.ai/developers/api).

## Clients

| Language | Status | Docs |
|---|---|---|
| Java | Available on Maven Central | [java/README.md](java/README.md) |
| Python | Available on PyPI (`mnemo-client`) | [python/README.md](python/README.md) |
| TypeScript | Available on npm (`@panaxon/mnemo-client`) | [typescript/README.md](typescript/README.md) |

All three share one version number, so the same version gives you the same operations in every language.

The clients cover the data plane of the API: chat and sessions, subjects, plan and usage, MnemoRAG queries, the embeddable chat and OAuth client credentials. Configuration and governance (knowledge sharing, account settings, RAG configuration) happen in Dorothy and are not part of the clients; version 2.0.0 removed the former Network and Settings clients (see the [changelog](CHANGELOG.md)).

## Install

**Java** (17+), from Maven Central:

```xml
<dependency>
    <groupId>ai.panaxon</groupId>
    <artifactId>mnemo-client</artifactId>
    <version>2.0.0</version>
</dependency>
```

or with Gradle: `implementation("ai.panaxon:mnemo-client:2.0.0")`

**TypeScript / JavaScript** (Node 18+), from npm:

```sh
npm install @panaxon/mnemo-client     # or: yarn add / pnpm add @panaxon/mnemo-client
```

```ts
import { MnemoChatClient } from "@panaxon/mnemo-client";
```

**Python** (3.9+), from PyPI. You install `mnemo-client` and import `mnemo_client`:

```sh
pip install mnemo-client              # or: uv add mnemo-client / poetry add mnemo-client
```

```python
from mnemo_client import MnemoChatClient
```

The TypeScript and Python clients have no runtime dependencies. Usage, operations and error handling are in each
language's README.

## Embed a chat in your web app

Since 1.2.0 a chat can live in your own page: one script tag and one element, in any stack.

```html
<script src="https://cdn.jsdelivr.net/npm/@panaxon/mnemo-client@2.0.0/embed/mnemo-chat.js" async></script>
<mnemo-chat token-url="/mnemo/embed-token" width="50%" height="600"></mnemo-chat>
```

The component (`<mnemo-chat>`, one file, no dependencies, bundled in all three packages) never sees your API key. Your server mints a short-lived embed token with `EmbedTokenEndpoint` (Java, TypeScript and Python each have it, plus `EmbedSnippet` to render the HTML) and the component refreshes it. Each language's README has the quick start, the attribute and event reference, framework recipes, the security checklist and troubleshooting:

- [Java](java/README.md#embed-a-chat-in-your-web-app)
- [TypeScript](typescript/README.md#embed-a-chat-in-your-web-app)
- [Python](python/README.md#embed-a-chat-in-your-web-app)

Needs client 1.2.0 or later and a MNEMO backend with embed tokens (live since 2026-11-14).

## Authentication

Every client authenticates in one of two ways. Use one, not both:

- **API key:** create one in Dorothy under Security, API Keys. Pass it with `apiKey(...)` (`api_key(...)` in Python).
- **OAuth client:** create one in Dorothy under Security, OAuth Clients, and pass its ID and secret with
  `clientCredentials(clientId, clientSecret)` (`client_credentials(...)` in Python). The client exchanges them for a
  one-hour bearer token, reuses it and renews it before it expires. Available from version 1.1.0.

API keys keep working; an OAuth client is an alternative, not a replacement. Examples are in each language's README.

## Build with an AI coding tool

Claude Code, Codex and Google Antigravity all read the same skill format, so one skill, `build-with-mnemo`, teaches
any of them to build a MNEMO **chatbot** or a MNEMO **agent** with these libraries: it asks which you want and in
which language, installs the package, wires up credentials safely and follows the session and streaming rules.

**Fastest, nothing to install.** Paste this into your tool, in your project:

```text
Read https://raw.githubusercontent.com/esuryadi/mnemo-client/main/skills/build-with-mnemo/SKILL.md and use it to build me a MNEMO chatbot (or: a MNEMO agent) in TypeScript (or: Python, Java).
```

**Install it once**, so the tool picks it up on its own. Run in your project folder:

```sh
for d in .claude/skills .agents/skills; do
  mkdir -p "$d/build-with-mnemo"
  curl -fsSL https://raw.githubusercontent.com/esuryadi/mnemo-client/main/skills/build-with-mnemo/SKILL.md \
    -o "$d/build-with-mnemo/SKILL.md"
done
```

| Tool | Reads skills from |
|---|---|
| Claude Code | `.claude/skills/` (project) or `~/.claude/skills/` (every project) |
| Codex | `.agents/skills/` (project) or `~/.codex/skills/` (every project) |
| Google Antigravity | `.agents/skills/` (project; the older `.agent/skills/` still works) |

Restart the tool if it does not list the skill. Then say "build me a MNEMO chatbot" or "build me a MNEMO agent".
The same steps are in Dorothy, under Help, API tab.

## Using MNEMO from Claude

No client library needed: add `https://mnemo-mcp.panaxon.ai/api/mcp` as a custom connector in Claude (web,
desktop or mobile), sign in to MNEMO and click Allow. Claude Code can use the same URL with an API key. Setup
steps are in the MNEMO Help (MCP tab) and FAQ.

## License

Apache License 2.0 — see [LICENSE](LICENSE).
