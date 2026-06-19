# Contributing

Repo internal — Naraya.

## Alur Singkat

1. Branch dari `main`: `git checkout -b feat/nama-fitur`
2. Commit kecil + pesan jelas (conventional commits)
3. Push branch + buka PR review
4. Squash merge setelah approve

## Commit Types

- `feat:` fitur baru
- `fix:` bugfix
- `chore:` maintenance (deps, config)
- `docs:` docs saja
- `refactor:` ubah struktur tanpa ubah behavior

## Larangan

- Commit langsung ke `main`
- Push `.env` / secret
- Binary besar tanpa LFS