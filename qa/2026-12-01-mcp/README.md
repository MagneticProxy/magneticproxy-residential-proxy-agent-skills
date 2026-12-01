# MagneticProxy MCP production UI review

On 2026-12-01, an authorized [production account](https://app.magneticproxy.com/#/my-proxies) displayed **Use with MCP**. Opening it showed a setup dialog and an **Open the lesson** link to the production [Proxy School guide](https://app.magneticproxy.com/#/proxy-school/connect-ai-agent). The lesson described signing in from a compatible client, starting with account or usage checks, preview and confirmation for changes, and completing payment in the browser. The [public access addendum](https://www.magneticproxy.com/mcp-terms) was available. The reviewed public integration landing URL returned 404, so the skill links to the production portal guide.

| Check | Observed |
|---|---|
| Production UI and guide | Account button, setup dialog and linked lesson loaded. |
| Existing workflows | Chrome and client setup remain available. The skill distinguishes a saved profile from a verified traffic exit. |
| New MCP connection or operations | No connector was installed or authorized. No MCP call, profile change, purchase or traffic test was performed. The UI review establishes the observed entry point for one account. |

Local validation covered the 27 repository tests, four skill folders and Markdown links. A supported client's authorized read-only first call and subsequent operations remain separate product tests.
