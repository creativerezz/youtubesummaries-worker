# YouTube Edge API Worker

A Cloudflare Worker that provides edge-cached YouTube metadata and transcript storage with auto-generated OpenAPI 3.1 documentation.

**Live API**: [youtube-transcript-storage.automatehub.workers.dev](https://youtube-transcript-storage.automatehub.workers.dev)

## Overview

This worker serves as an edge caching layer for YouTube data, combining:
- **Persistent D1 storage** for YouTube transcripts (SQLite at the edge)
- **KV caching** for temporary YouTube metadata/captions responses
- **OpenAPI schema** auto-generation via [chanfana](https://github.com/cloudflare/chanfana)
- **Integration tests** with [Vitest](https://vitest.dev/)

### Architecture

```
Client Request
    ↓
Cloudflare Worker (Global Edge)
    ├── /youtube/*      → KV Cache → Upstream YouTube Tools API
    ├── /transcripts/*  → D1 (SQLite) → Upstream FastAPI
    └── /tasks/*        → D1 (SQLite, demo CRUD)
```

## API Endpoints

### YouTube API (`/youtube/*`)
Cached YouTube metadata and captions with KV storage:

| Endpoint | Method | Purpose | Cache TTL |
|----------|--------|---------|-----------|
| `/youtube/metadata` | GET | Video metadata (title, author, thumbnail) | 24h |
| `/youtube/captions` | GET | Video captions/transcripts | 24h |
| `/youtube/cache/stats` | GET | KV cache statistics | - |
| `/youtube/cache/clear` | DELETE | Clear KV cache | - |

**Query Parameters**:
- `videoId` (required) - 11-character YouTube video ID
- `lang` (optional) - Language code (default: `en`)

### Transcripts API (`/transcripts/*`)
Persistent transcript storage in D1 with RapidAPI authentication:

| Endpoint | Method | Purpose | Auth Required |
|----------|--------|---------|---------------|
| `/transcripts/fetch` | POST | Fetch from upstream and store in D1 | ✅ |
| `/transcripts/` | GET | List all transcripts (paginated) | ✅ |
| `/transcripts/:videoId` | GET | Get single transcript | ✅ |
| `/transcripts/:videoId` | DELETE | Delete transcript | ✅ |

**Authentication**: All transcript endpoints require `X-RapidAPI-Proxy-Secret` header matching the `RAPIDAPI_PROXY_SECRET` environment variable.

### Tasks API (`/tasks/*`)
Demo CRUD endpoints for D1 table operations:

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/tasks` | GET | List all tasks |
| `/tasks` | POST | Create task |
| `/tasks/:id` | GET | Get task by ID |
| `/tasks/:id` | PUT | Update task |
| `/tasks/:id` | DELETE | Delete task |

## Quick Start

### Prerequisites
- Node.js 18+ and npm
- [Wrangler CLI](https://developers.cloudflare.com/workers/wrangler/install-and-update/) installed

### Installation

```bash
# Install dependencies
npm install

# Create D1 database (if not exists)
npx wrangler d1 create youtube-edge-db

# Update wrangler.jsonc with your database_id from the output above

# Create KV namespace (if not exists)
npx wrangler kv namespace create YOUTUBE_CACHE

# Update wrangler.jsonc with your KV namespace id from the output above
```

### Local Development

```bash
# Apply migrations locally and start dev server
npm run dev

# This runs:
# 1. wrangler d1 migrations apply DB --local
# 2. wrangler dev (starts at http://localhost:8787)

# View OpenAPI docs at http://localhost:8787/
```

### Testing

```bash
# Run integration tests
npm test

# Type checking
npm run typecheck

# Extract OpenAPI schema to console
npm run schema
```

**Test coverage**: 23 integration tests covering all endpoints, D1 operations, and KV caching.

### Deployment

```bash
# Apply migrations to production D1
npx wrangler d1 migrations apply DB --remote

# Deploy worker
npm run deploy

# Or use the predeploy script (runs migrations + deploy)
npm run predeploy && npm run deploy

# Monitor logs
npx wrangler tail
```

## Environment Variables

### Secrets (set via `wrangler secret put`)
- `RAPIDAPI_PROXY_SECRET` - Authentication secret for `/transcripts/*` endpoints (optional)

### Bindings (configured in `wrangler.jsonc`)
- `DB` - D1 database binding (`youtube-edge-db`)
- `YOUTUBE_CACHE` - KV namespace binding for caching

**No additional environment variables needed** - the worker uses bindings instead.

## Database Schema

### Transcripts Table
```sql
CREATE TABLE transcripts (
    video_id TEXT PRIMARY KEY NOT NULL CHECK(length(video_id) = 11),
    captions TEXT NOT NULL,
    language TEXT NOT NULL DEFAULT 'en',
    title TEXT NOT NULL,
    author TEXT NOT NULL,
    thumbnail_url TEXT,
    source_url TEXT NOT NULL,
    fetch_count INTEGER NOT NULL DEFAULT 1,
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    last_accessed DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

### Tasks Table (Demo)
```sql
CREATE TABLE tasks (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL,
    description TEXT,
    completed INTEGER NOT NULL DEFAULT 0,
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

## Project Structure

```
apps/worker/
├── src/
│   ├── endpoints/
│   │   ├── transcripts/       # D1 transcript storage endpoints
│   │   │   ├── router.ts      # Transcript router (with auth)
│   │   │   ├── transcriptFetch.ts
│   │   │   ├── transcriptGet.ts
│   │   │   ├── transcriptList.ts
│   │   │   └── transcriptDelete.ts
│   │   ├── youtube/           # KV cached YouTube endpoints
│   │   │   ├── router.ts      # YouTube router
│   │   │   ├── metadata.ts    # Video metadata
│   │   │   ├── captions.ts    # Video captions
│   │   │   └── cacheStats.ts  # Cache management
│   │   └── tasks/             # Demo CRUD endpoints
│   ├── middleware/
│   │   └── rapidApiAuth.ts    # RapidAPI authentication
│   ├── types.ts               # TypeScript types
│   └── index.ts               # Main router + OpenAPI setup
├── migrations/                # D1 database migrations
│   ├── 0001_add_tasks_table.sql
│   ├── 0002_add_transcripts_table.sql
│   └── 0003_add_timestamps_column.sql
├── tests/                     # Vitest integration tests
│   ├── vitest.config.mts
│   └── worker.test.ts
├── wrangler.jsonc             # Cloudflare Worker config
└── package.json
```

## Tech Stack

| Technology | Purpose |
|------------|---------|
| [Hono](https://hono.dev/) | Fast, lightweight web framework |
| [chanfana](https://github.com/cloudflare/chanfana) | OpenAPI 3.1 auto-generation and validation |
| [Cloudflare D1](https://developers.cloudflare.com/d1/) | Edge SQLite database (persistent storage) |
| [Cloudflare KV](https://developers.cloudflare.com/kv/) | Edge key-value store (caching) |
| [Vitest](https://vitest.dev/) | Integration testing |
| [Zod](https://zod.dev/) | Schema validation |

## API Documentation

The worker auto-generates OpenAPI 3.1 schema and serves interactive documentation at the root path (`/`).

### Extract OpenAPI Schema

```bash
# Print schema to console
npm run schema

# Or via curl (when running)
curl http://localhost:8787/openapi.json > openapi.json
```

### Example API Requests

```bash
# Get video metadata (KV cached)
curl "https://youtube-transcript-storage.automatehub.workers.dev/youtube/metadata?videoId=dQw4w9WgXcQ"

# Get video captions (KV cached)
curl "https://youtube-transcript-storage.automatehub.workers.dev/youtube/captions?videoId=dQw4w9WgXcQ&lang=en"

# Fetch and store transcript (requires auth)
curl -X POST \
  -H "X-RapidAPI-Proxy-Secret: YOUR_SECRET" \
  -H "Content-Type: application/json" \
  -d '{"videoId": "dQw4w9WgXcQ"}' \
  "https://youtube-transcript-storage.automatehub.workers.dev/transcripts/fetch"

# Get stored transcript (requires auth)
curl -H "X-RapidAPI-Proxy-Secret: YOUR_SECRET" \
  "https://youtube-transcript-storage.automatehub.workers.dev/transcripts/dQw4w9WgXcQ"

# Check KV cache stats
curl "https://youtube-transcript-storage.automatehub.workers.dev/youtube/cache/stats"
```

## Deployment Notes

### CI/CD
- **Automatic deployment**: GitHub Actions workflow (`.github/workflows/deploy-worker.yml`) deploys on push to `main`
- **Manual deployment**: `npm run deploy` from local machine

### Production URLs
- **Worker**: `youtube-transcript-storage.automatehub.workers.dev`
- **OpenAPI docs**: Root path (`/`) serves interactive documentation

### Rate Limiting
- No built-in rate limiting (relies on Cloudflare's default protections)
- Consider adding [Cloudflare Rate Limiting](https://developers.cloudflare.com/waf/rate-limiting-rules/) for production

## Development Tips

### Working with D1

```bash
# List databases
npx wrangler d1 list

# Execute SQL query (local)
npx wrangler d1 execute DB --local --command "SELECT * FROM transcripts LIMIT 5"

# Execute SQL query (remote)
npx wrangler d1 execute DB --remote --command "SELECT * FROM transcripts LIMIT 5"

# Create new migration
echo "-- Migration description" > migrations/$(date +%Y%m%d%H%M%S)_my_migration.sql
```

### Working with KV

```bash
# List KV namespaces
npx wrangler kv namespace list

# Get KV value (remote)
npx wrangler kv key get --namespace-id=YOUR_ID "youtube:metadata:dQw4w9WgXcQ"

# Delete KV key (remote)
npx wrangler kv key delete --namespace-id=YOUR_ID "youtube:metadata:dQw4w9WgXcQ"
```

### Debugging

```bash
# View live logs
npx wrangler tail

# View logs for specific worker
npx wrangler tail youtube-edge-api

# View logs with filtering
npx wrangler tail --format=pretty
```

## Troubleshooting

### D1 migrations fail
```bash
# Check migration status
npx wrangler d1 migrations list DB --local

# Force re-apply (local only)
rm -rf .wrangler/state/v3/d1
npm run seedLocalDb
```

### KV cache not working
- Verify `YOUTUBE_CACHE` binding exists in `wrangler.jsonc`
- Check KV namespace ID matches your actual namespace
- KV has eventual consistency (may take a few seconds)

### Type errors in development
```bash
# Regenerate Cloudflare types
npm run cf-typegen

# Check for type errors
npm run typecheck
```

### Tests failing
```bash
# Run tests with verbose output
npx vitest run --reporter=verbose --config tests/vitest.config.mts

# Run specific test file
npx vitest run tests/worker.test.ts
```

## Learn More

- [Hono Documentation](https://hono.dev/docs)
- [chanfana Documentation](https://chanfana.com/)
- [Cloudflare D1 Documentation](https://developers.cloudflare.com/d1/)
- [Cloudflare KV Documentation](https://developers.cloudflare.com/kv/)
- [Wrangler CLI Reference](https://developers.cloudflare.com/workers/wrangler/commands/)

## License

Part of the [YouTube Summaries](https://github.com/yourusername/youtubesummaries) monorepo.
