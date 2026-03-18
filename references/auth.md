# Cassette Auth

## Production

Use production by default:

```bash
cassette auth login --token YOUR_API_TOKEN
```

The CLI defaults to `https://cassette.sh`.

## Local Development

For a local Cassette app:

```bash
cassette auth login --token YOUR_API_TOKEN --base-url http://127.0.0.1:3000
```

## Verify Auth

```bash
cassette auth whoami
```

## Reset Saved Credentials

```bash
cassette auth logout
```

## Common Failure Modes

- `HTTP 404 Not Found`
  - likely wrong base URL
  - check whether the target should be production or a local Cassette server

- `No API token configured`
  - the user has not run `cassette auth login`

- `HTTP 401`
  - the API token is invalid, revoked, or for the wrong environment

## How Users Get an API Token

In the Cassette web app:

1. Open `Settings`
2. Open `API Keys`
3. Create a new key
4. Copy the token immediately

API keys are organization-scoped and typically admin-managed.
