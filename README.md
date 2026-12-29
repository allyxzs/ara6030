# Housing & Condominium Curator · ARA 6030

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara6030/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara6030/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Housing & Condominium Curator logo">

**Organizer for keys, doorman and deliveries.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Organizer for keys, doorman and deliveries. The demo is offline and deterministic: same input, same output, every time.

- Rank by the neighborhood you actually live in: your streets, prices, routes and notes on this device beat any generic list, and neighbor and home data stay private.
- A home kept in small repairs never becomes a big one: maintenance, bills and neighborly rules on a calm schedule.
- Progress is information, not pressure: a slower city week is data for the plan, and real life sets the pace before any deadline. For health or emergency decisions, seek a qualified professional or emergency services.
- Everything stays on this device: export a local JSON backup you control; nothing about your neighbors, your home or you is sent anywhere.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:60300> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Entries to rank (home maintenance tasks)** = `80.0`
- **Already ranked** = `20.0`
- **Ranked per week** = `2.0`
- **Weeks of curation** = `6.0`

Outputs:

- **Still to rank**: `60.0`
- **Needed per week**: `10.0`
- **Projected ranked**: `32.0`
- **Progress so far (%)**: `25.0`

```console
$ ./bin/ara6030 demo
Housing & Condominium Curator
{"agent": "ara6030", "name": "Housing & Condominium Curator", "inputs": [80.0, 20.0, 2.0, 6.0], "result": [60.0, 10.0, 32.0, 25.0]}
$ ./bin/ara6030 calculate 80.0 20.0 2.0 6.0 1
```

![Headline figure by pace](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara6030","port":60300}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your neighbors, home and notes never leave this machine; export and import are local JSON files you control.

## Honest limits

Educational, local-first tool: no accounts, no tracking, nothing leaves this device; no data about neighbors or your home is sent anywhere. It does not replace a qualified professional or emergency services and gives no personalized health or safety recommendation. Health and emergencies are educational only: in an emergency, call the emergency services. A home kept in small repairs never becomes a big one: maintenance, bills and neighborly rules on a calm schedule.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math with a hand-checked case, pace factor, validation, educational limits in the three languages, local export/import, trilingual page, accessibility example - skip link, visible focus, aria-live, reduced motion, alt text - linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (60xx · Neighborhood, City & Urban Life).
