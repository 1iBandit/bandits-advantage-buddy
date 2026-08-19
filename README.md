# Bandit’s Advantage — Buddy

Public **Buddy landing page**. Not a Power App.

A Buddy clicks the logo in the letter and lands here. They type one ticker. They get an eight-second snapshot.

## Letter URL

```
https://1ibandit.github.io/bandits-advantage-buddy/?ticker=MATX&from=letter&who=somehash
```

- `ticker` — optional. Call letters only.
- `from` / `who` — letter tokens. Never a raw email.

## Architecture (do not mix)

| Surface | What it is | Letter may link? |
|---|---|---|
| **This page** | Public Buddy card | Yes |
| **Power Apps** | Internal analyst / friend / portfolio tools | Never |

Power Apps URLs require a tenant, an environment GUID, an app GUID, and AAD login. Buddies do not have those. `default-bandits-advantage-buddy` is a nickname, not an environment id.

## What this page will not do

- Invent a price or a room
- Send anyone into Power Apps
- Store raw email
- Act as a trading terminal

The snapshot lake on this page is a Buddy slice, not the live nightly tape. Names in the universe without a clean tape fail closed.
