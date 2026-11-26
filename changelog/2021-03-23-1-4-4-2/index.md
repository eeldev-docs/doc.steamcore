---
title: SteamCore 1.4.4.2
slug: 1-4-4-2
---

## **General**

- Cleaned up all Async callbacks
- All async callbacks are now run on the gamethread
- Fixed **bEnabled** setting getting disabled when changing SteamCore settings

## **UGC**

- **GetItemState** function now also returns an array of Item States rathern than just a flag (integer)

## **MatchmakingServers**

- Fixed UTF to TCHAR conversion for Server Info
