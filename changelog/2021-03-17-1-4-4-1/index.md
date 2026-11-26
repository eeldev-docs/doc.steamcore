---
title: SteamCore 1.4.4.1
slug: 1-4-4-1
---

## **General**

- Project Settings are now saved to the **DefaultEngine.ini** config file rather than the Engine.ini file in Project\\Saved directory
- Fixed **GameVersion** not being set in DefaultEngine.ini
- Removed **bForceGameThreadExecution** from Project Settings, the plugin will always execute callbacks on the GameThread now
- Removed **bWasSuccessful** from AsyncTasks ToString() output
