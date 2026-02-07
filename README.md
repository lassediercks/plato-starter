# Plato Demo

This is a full Phoenix application demonstrating how to integrate Plato CMS.

## Running the Demo

### With Docker (Recommended)

```bash
docker compose up
```

Visit:
- **Frontend**: http://localhost:4500
- **CMS Admin**: http://localhost:4500/admin/cms

### Local Development

```bash
# Install dependencies
mix deps.get

# Create and migrate database
mix ecto.create

# Copy Plato migrations (first time only)
mix plato.install

# Run migrations
mix ecto.migrate

# Start the server
mix phx.server
```

Visit:
- **Frontend**: http://localhost:4000
- **CMS Admin**: http://localhost:4000/admin/cms
