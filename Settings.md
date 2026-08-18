# Settings

User panel reachable from `/settings` (automatically redirects to `/settings/profile`).

## Profile (`/settings/profile`)

- Edit the account's name and email.
- If the email is changed, the **email verification** status is reset and must be reconfirmed.
- **Account deletion**: permanently deletes the user, invalidates the session, and regenerates the CSRF token.

## Security (`/settings/security`)

Password, 2FA, and passkeys — see [Authentication and Security](Authentication-and-Security) for full details. Accessing the page requires password confirmation (`RequirePassword`).

## Appearance (`/settings/appearance`)

Interface theme: **light**, **dark**, or **automatic** (based on system preferences).

## API Tokens (`/settings/api-tokens`)

Create and revoke personal access tokens used to authenticate AI agents connecting to the [MCP server](MCP-Server) over HTTP (Docker/web deployments only — the desktop app's local MCP transport needs no token). A token's plaintext value is shown once, at creation time.
