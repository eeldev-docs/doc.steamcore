---
title: SteamCore 1.1
slug: 1-1
---

![](<./01-bebc5156ed1b51cd1cd703d17d695b0d.png>)

Added a Macro to define what Steam SDK version we’re using.  
(UE 4.24 contains both SDK 1.42 and 1.46), this allows us to compile the plugin for both UE 4.23 and 4.24 without having to manage two seperate projects.  

The caveat with this method is that all functions and subsystems will list as available in 4.23 but will not return the expected result since 4.23 doesn’t have the correct Steam SDK 1.46 version.

### **New Interfaces**

- **ISteamNetworkingUtils**  
  Steam SDK 1.46 (**UE 4.24**+) *(will **not work** in UE 4.23)*
- **ISteamInput**  
   Steam SDK 1.46 (**UE 4.24**+) *(will **not work** in UE 4.23)*
- **ISteamRemotePlay**  
   Steam SDK 1.46 (**UE 4.24**+) *(will **not work** in UE 4.23)*
- **ISteamScreenshots**
- **ISteamAppList**
- **ISteamParentalSettings**
- **ISteamMusic**

**ISteamVideo**

- Removed **BroadcastUploadStart\_t** callback (removed in SDK 1.46)
- Removed **BroadcastUploadStop\_t** callback (removed in SDK 1.46)

**ISteamApps**

- Removed **NewLaunchQueryParameters\_t** callback (removed in SDK 1.46)
- Added **BIsSubscribedFromFamilySharing** function (SDK 1.43)+

**ISteamFriends**

- Added **ActivateGameOverlayToWebPage** function (SDK 1.46 only)

**ISteamUGC**

- Added **SetAllowLegacyUpload** function (SDK 1.43+)

**General Changes**

- Added **ToString**() to all Async Tasks to properly output a debugging string when failed/succeeded
- Added **DisabledSubsystems** to Plugin Settings
- Added **AsyncTaskTimeout** to Plugin Settings
- Misc code cleanup
- Plugin will now compile for **Linux**

![](<./02-e5c2610c1cb2ee503f697df2dbb2d2a0.png>)

![](<./03-e1cdd893f80453c19ea43d6403507127.png>)
