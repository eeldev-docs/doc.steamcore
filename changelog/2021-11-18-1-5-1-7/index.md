---
title: SteamCore 1.5.1.7
slug: 1-5-1-7
---

## **GENERAL**

- Fixed a crash when shutting down the application with a async function in flight
- Removed AsyncTimeout from Plugin Settings as it was no longer used
- Removed Logging from Plugin Settings as it was no longer used, see [**Logging example**](<https://eeldev.com/index.php/docs/steamcore/bonus-examples/logging/>)how to enable logging for the plugin
- All Async functions now have a **timeout** parameter that you can set, this timeout value determines the maximum amount of time a function will run until its **cancelled** if we don’t get a callback from Steam

![](<./01-timeout1.png>)

![](<./02-timeou2.png>)
