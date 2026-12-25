# Presto Timer & TTC Transit — Case Study

Toronto transit companion: live arrivals plus a 2-hour transfer-window timer with staged notifications.

[App Store](https://apps.apple.com/in/app/presto-timer-ttc-transit/id6757623626) · Android: Google Play (Presto Timer & TTC Transit)

## Problem

TTC riders get a 2-hour transfer window after tapping, but nothing tells them how much of it is left. Combining that timer with trustworthy live arrival data from multiple transit feeds is the product.

## Architecture

```mermaid
flowchart LR
  F1[GTFS static] --> E[Supabase Edge Functions]
  F2[GTFS-Realtime] --> E
  F3[BusTime feed] --> E
  E --> M[Merged arrivals + cache]
  M --> A[Expo app]
  A --> N[30/15/5 min notifications]
```

Edge Functions merge static schedules, GTFS-Realtime, and BusTime data, with a TTL cache in front of regional (GO/Metrolinx) feeds to stay within rate limits.

## Key engineering decisions

- **Merge server-side, not on device:** one normalized arrivals model, smaller client, cache shared across users.
- **Notification design:** staged 30/15/5-minute warnings before the transfer window expires, plus proximity alerts.
- **Honest tradeoff:** maps are WebView embeds rather than native map modules — faster to ship, less native feel.

## Stack

Expo · React Native · TypeScript · Supabase Edge Functions · GTFS / GTFS-Realtime · local notifications

## What I'd do next

Native maps, more transit agencies, and widget support.

---
*Case study only: this repository contains documentation, not source code. The product code is private (commercial app). Architecture is described at a high level; a code walkthrough is available in interviews.*
