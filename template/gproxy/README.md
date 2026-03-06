# gproxy

`gproxy` is a high-performance multi-provider LLM gateway with a built-in admin frontend.

## Features

- Unified downstream APIs compatible with OpenAI / Claude / Gemini style routes
- Provider-level and credential-level routing
- Built-in admin console and user self-service key management
- Request history and usage statistics
- SQLite persistence with a mounted data directory

## Default Runtime

- Port: `8787`
- Persistent data directory: `/app/data`
- Default SQLite DSN: `sqlite:///app/data/gproxy.db?mode=rwc`

## Template Inputs

- `admin_key`: admin login password for the `admin` user
- `proxy_url`: optional upstream egress proxy URL
- `rust_log`: Rust log filter
- `volume_size`: persistent volume size in Gi

## After Deployment

1. Open the generated domain.
2. Sign in with username `admin`.
3. Use the configured `admin_key` as the password.
4. Configure providers, credentials, and routing rules in the admin console.
