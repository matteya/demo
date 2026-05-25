# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Repository Is

This is a **my-json-server** demo repository. The sole artifact is `db.json`, which is served as a live REST API at:

```
https://my-json-server.typicode.com/matteya/demo
```

The service is hosted by [typicode](https://github.com/typicode/my-json-server) — no local server, no build step, no deployment pipeline. Changes to `db.json` on the `master` branch are reflected in the live API automatically.

## Data Structure (`db.json`)

The file defines three resources:

- **posts** — `{ id, title }`
- **comments** — `{ id, body, postId }` (postId is a foreign key to posts)
- **profile** — `{ name }` (singleton resource, not an array)

## API Behavior

my-json-server exposes full REST routes from the JSON:

| Method | Route | Description |
|--------|-------|-------------|
| GET | `/posts` | List all posts |
| GET | `/posts/:id` | Get single post |
| GET | `/posts/:id/comments` | Get comments for a post |
| GET | `/comments?postId=1` | Filter comments by postId |
| GET | `/profile` | Get profile (singleton) |

POST/PUT/PATCH/DELETE are accepted but **do not persist** — the hosted service treats `db.json` as read-only state.

## Making Changes

Edit `db.json` directly. The only constraint: `id` fields must be unique integers within each resource array. Commit and push to `master` to update the live API.
