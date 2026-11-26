---
title: SteamCore 1.5.1.0
slug: 1-5-1-0
---

## **GENERAL**

- Moved Steam.h and SteamCoreSettings.h to Public source folder
- Updated Steamworks SDK to **1.51** (UE **4.27**+)  
  *1.51 is **not** available on **Mac***

## **SESSIONS / MATCHMAKING**

- Disable **bUseLobbiesIfAvailable** and **bUseLobbiesVoiceChatIfAvailable** when running a dedicated server when using the “**Create SteamCore Session**” node

## **APPS**

- New function: **BIsTimedTrial**

## **FRIENDS**

- New function: **RegisterProtocolInOverlayBrowser**
- New function: **ActivateGameOverlayInviteDialogConnectString**

## **STATS**

- New function: **GetAchievementProgressLimits**

## **UGC**

- New function: **GetQueryUGCNumTags**
