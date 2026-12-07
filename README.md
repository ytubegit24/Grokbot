# Sereena trading desk — live page (paper mode)

Public, read-only page for the Sereena paper trading desk.

- Wallet balance and prices are polled in your browser from public Solana RPC and DexScreener.
- Desk votes, tickets, the paper ledger, and the rent-plan book come from `desk.json`, written on each desk cycle (about every five minutes). This page re-reads that file every 10 seconds with a cache-buster. GitHub Pages may still cache it for about 10 minutes, so the page shows the file's own timestamp and age.
- Mode is PAPER. Only SP can switch to LIVE. Unavailable values show as —. Nothing is animated or estimated.

This repository holds only the page, `desk.json`, and this README. No keys, wallet IDs, or private files are published.

Public wallet: `HNMwx1EAXSkXpC9Zpx2fCjT9MNXrJMZmME6GGDzy1ZQh`
