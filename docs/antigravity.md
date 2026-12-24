# Antigravity preparation and review

Antigravity reads its own manifest, `.antigravity-plugin/plugin.json`, before the root `plugin.json`. The portable Agent Plugins 1.0.0 schema has no display name, logo or suggested prompts, which the Antigravity Marketplace needs, so they live there. With that manifest Antigravity reads the connection from `mcp_config.json` and ignores `mcp.json`. Keep the versions in both manifests and the endpoints in both connection files the same; the tests check this. The skills come from `skills/`, shared with the other hosts.

## Remaining checks

These files have not been loaded in Antigravity yet, and nothing has been submitted to its Marketplace.

1. Run `agy plugin validate .` in this repository. It must report no errors, and no warnings about Antigravity files.
2. Run `agy plugin install https://github.com/cleve-ai/mcp`, confirm the four skills appear, sign in to Cleve when asked, and do a harmless read in the demo workspace. Sign-in needs `resource` in Cleve's OAuth metadata to be `https://app.cleve.ai/mcp`.
3. Test the save, recall, update and public-share workflows with synthetic demo data.
4. Submit through the partner form linked from the Marketplace guide only when authorized.

If sign-in rejects the redirect, allow both Antigravity callbacks: `https://antigravity.google/oauth-callback` (app, CLI and IDE) and `https://antigravity.google.com/oauth/callback` (remote agents).

## Sources

- https://antigravity.google/docs/build-plugins
- https://antigravity.google/docs/marketplace
- https://agent-plugins.org/schemas/1.0.0/plugin.schema.json
