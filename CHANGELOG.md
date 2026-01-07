# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Deployment

- **deploy**: Deploy worker to Cloudflare with D1 database and migrations
  - Created new D1 database `youtube-edge-db` (ID: `2d97b587-183c-406c-bd29-85b4788c9382`)
  - Updated `wrangler.jsonc` with new database ID
  - Applied all migrations successfully:
    - `0001_add_tasks_table.sql`
    - `0002_add_transcripts_table.sql`
    - `0003_add_timestamps_column.sql`
  - Deployed worker `youtube-edge-api` to `https://youtube-edge-api.automatehub.workers.dev`
  - Version ID: `9a1383e4-1ef0-4fdd-8a1b-1f73e21f46f3`
  - Worker startup time: 12 ms
  - Bindings configured: D1 Database (`youtube-edge-db`) and KV Namespace (`YOUTUBE_CACHE`)

