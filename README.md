# Zero Suite Provider Registry

Community-maintained provider integrations for [Zero Suite](https://github.com/zero-suite/zero).

## Categories

- **cost/** — AI and cloud spend tracking (Anthropic, OpenAI, Groq, Convex, Supabase, ...)
- **deploy/** — Deployment platforms (Vercel, Coolify, Railway, Render, Fly, ...)
- **log/** — Log providers (Axiom, Better Stack, Datadog, Sentry, ...)
- **monitor/** — Monitoring (Checkly, UptimeRobot, PostHog, ...)

## Add a Provider

1. Copy an existing `.toml` from the same category
2. Fill in `id`, `name`, `category`, `description`, `[auth]`, `[endpoints]`
3. Open a PR — CI validates the schema automatically

## Usage

```bash
vz update-providers   # pull latest from this registry
```
