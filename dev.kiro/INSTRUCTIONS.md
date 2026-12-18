# RPG AI Selfie Power

Official remote MCP server for RPG AI Selfie. Create face-locked fantasy RPG portraits from selfies directly in chat, browse 39+ character races, 30 classes and scenes, and 8 poses, manage selfie pools, and monitor portrait orders and job outputs.

## Authentication

Uses native Streamable HTTP (`https://rpgaiselfie.com/mcp`) with OAuth 2.1 (RFC 9728 + RFC 8414 + DCR + PKCE `S256`). Sign in when Kiro prompts for OAuth authorization.

## Tools

- `list_character_options` (Read-only): Browse 39+ character races, 30 classes/scenes, and 8 supported poses.
- `list_selfie_pools` (Read-only): List saved selfie pools on your RPG AI Selfie account.
- `list_orders` (Read-only): List custom portrait orders and order metadata.
- `list_recent_jobs` (Read-only): Check recent portrait generation job statuses and output links.
- `create_selfie_pool` (Write): Create a new selfie pool for face-locked character portrait runs.
- `add_selfie_to_pool` (Write): Add an uploaded photo reference to an existing selfie pool.
- `generate_portrait` (Write (confirm)): Generate a custom fantasy RPG portrait order (uses account gold/credits).

## Safety & Support

- Always prefer read-only inspection tools before proposing writes or credit-consuming operations.
- Privacy Policy: https://rpgaiselfie.com/privacy-policy
- Terms of Service: https://rpgaiselfie.com/terms-and-conditions
- Support: `mcp@peacekeeper.com`
