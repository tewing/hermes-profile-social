# hermes-profile-social

Hermes profile for mining your own DM history from official social media data exports (Facebook, Instagram, Reddit). See `distribution.yaml` and `SOUL.md`.

The deployment must install the [`social` plugin](https://github.com/tewing/social-hermes-plugin) (a distribution can't ship plugins). Point `HINDSIGHT_*` at a bank used by this profile only. For live Instagram DMs the deployment also registers the [`mcp-instagram-dm`](https://www.npmjs.com/package/mcp-instagram-dm) MCP, read-only via `tools.include`, with the `INSTAGRAM_*` cookies.

Releases: bump `version:` in `distribution.yaml`; merging to `main` tags `v<version>`. Deployments pin that tag.
