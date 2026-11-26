---
title: SteamCore 1.4.1.2
slug: 1-4-1-2
---

## **General**

- Added a **SteamCoreGameMode**, this class purpose is to provide an easy way to override the **PreLogin** function to bypass the unique id check. You can reparent your blueprint class to the **SteamCoreGameMode** class if you wish to override this.  
  Related error: *incompatible\_unique\_net\_id*
