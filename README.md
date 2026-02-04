# Tracker data

This repo stores personal tracking data in simple YAML files.

## Files

- `data/games.yml`
- `data/books.yml`
- `data/movies.yml`

## Conventions

- One entry per item.
- Each entry can include type-specific fields (e.g., `platform`, `author`).
- `released` is the release year.
- `thoughts` is free text.
- `log` is an array that records each time you played/read/watched an item.
- Use ISO dates (`YYYY-MM-DD`) for `started` and `finished`.

## Example

```yaml
- title: Hollow Knight
  released: 2017
  platform: Switch
  thoughts: Tight combat and beautiful atmosphere.
  log:
    - started: 2024-11-01
      finished: 2024-11-20
    - started: 2024-12-20
      finished: 2025-01-05
```

## CLI (Ruby)

```bash
bin/tracker types
bin/tracker list games
bin/tracker recent books --limit 5
bin/tracker stats
```
