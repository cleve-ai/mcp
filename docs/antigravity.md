# Antigravity preparation and review

Antigravity reads its own manifest, `.antigravity-plugin/plugin.json`, before the root `plugin.json`. The portable Agent Plugins 1.0.0 schema has no display name, logo or suggested prompts, which the Antigravity Marketplace needs, so they live there. With that manifest Antigravity reads the connection from `mcp_config.json` and ignores `mcp.json`. Keep the versions in both manifests and the endpoints in both connection files the same; the tests check this. The skills come from `skills/`, shared with the other hosts.

## Checked

On 25 December 2026, with the Antigravity app 2.43.1 and CLI 1.6.4 on macOS, version 1.1.0 installed from this repository with its four skills. Sign-in, a read of recent docs, the doc cards, a preview and going back all worked.

`agy plugin validate .` passes with two expected warnings: `mcp.json` is never loaded, and the root `plugin.json` is ignored. Both files are for other hosts. `--strict` turns the warnings into a failure.

## Remaining checks

1. Test the save, recall, update and public-share workflows with synthetic demo data.
2. Submit through the partner form linked from the Marketplace guide only when authorized. Nothing has been submitted yet.

Sign-in needs `resource` in Cleve's OAuth metadata to be `https://app.cleve.ai/mcp`. If sign-in rejects the redirect, allow both Antigravity callbacks: `https://antigravity.google/oauth-callback` (app, CLI and IDE) and `https://antigravity.google.com/oauth/callback` (remote agents).

## Sources

- https://antigravity.google/docs/build-plugins
- https://antigravity.google/docs/marketplace
- https://agent-plugins.org/schemas/1.0.0/plugin.schema.json
