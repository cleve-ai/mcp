# Antigravity preparation and review

Antigravity reads its own manifest, `.antigravity-plugin/plugin.json`, before the root `plugin.json`. The portable Agent Plugins 1.0.0 schema has no display name, logo or suggested prompts, which the Antigravity Marketplace needs, so they live there. With that manifest Antigravity reads the connection from `mcp_config.json` and ignores `mcp.json`. Keep the versions in both manifests and the endpoints in both connection files the same; the tests check this. The skills come from `skills/`, shared with the other hosts.

`mcp_config.json` also sends the header `X-Cleve-Client: antigravity`. The server then also offers a tool that opens a Cleve side pane beside the chat; other hosts are not offered it. The pane comes from the server and calls the same Cleve tools as the agent, with the same sign-in; nothing extra runs on the computer.

## Checked

On 25 December 2026, with the Antigravity app 2.43.1 and CLI 1.6.4 on macOS, version 1.1.0 installed from this repository with its four skills. Sign-in, a read of recent docs, the doc cards, a preview and going back all worked. With version 1.1.1, saving a doc, editing it and making a public link worked too.

On 26 December 2026 the side pane was tried in the same app against a test server with made-up docs. It opened beside the chat and across the whole window, and reading, editing, commenting, databases and sending a question to the chat worked. Sign-in was tried with the header set, and both reached the server together.

`agy plugin validate .` passes with two expected warnings: `mcp.json` is never loaded, and the root `plugin.json` is ignored. Both files are for other hosts. `--strict` turns the warnings into a failure.

## Remaining checks

1. With version 1.2.0 installed, open a doc in the side pane, edit it and check the edit in Cleve.
2. The plugin was submitted to the Marketplace through the partner form on 25 December 2026 and is waiting for review. Once it is listed, update the README's install steps.

Sign-in needs `resource` in Cleve's OAuth metadata to be `https://app.cleve.ai/mcp`. If sign-in rejects the redirect, allow both Antigravity callbacks: `https://antigravity.google/oauth-callback` (app, CLI and IDE) and `https://antigravity.google.com/oauth/callback` (remote agents).

## Sources

- https://antigravity.google/docs/build-plugins
- https://antigravity.google/docs/marketplace
- https://agent-plugins.org/schemas/1.0.0/plugin.schema.json
