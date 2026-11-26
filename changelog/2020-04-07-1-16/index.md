---
title: SteamCore 1.16
slug: 1-16
---

- Added **IsEqual** and **IsNotEqual** blueprint nodes for PublishedFileID type
- Added **IsNotEqual** blueprint node for SteamID type
- Added overloaded C++ operators **!=** and **==** for comparing FPublishedFileID
- Added overloaded C++ operator **!=** for comparing FSteamID
- Added BitFlags meta tag to **ESteamItemState** enum
- Fixed Documentation for SteamUtils
- **CreateSteamCoreSession** should now work with all subsystems
- **FindSteamCoreSession** should now work with all subsystems
- **DestroySteamCoreSession** should now work with all subsystems
- Renamed **GetEnumAsString** function
- Fixed packaging with **Nativization** enabled

![](<./01-928c9111ac5015b4c817bc728e1cee2c.png>)

![](<./02-56d9aaa33829adeadb0dbed3e07cb3ed.png>)

### **ISteamRemotePlay**

- Added a function to invite friends to play via Remote Play Together (**BSendRemotePlayTogetherInvite**) (*UE 4.25+*)

### **ISteamUser**

- Added **RequestEncryptedAppTicket** nodes
- Added **RequestStoreAuthURL** nodes

![](<./03-6119e053fe2d331624bb0ce4532d8c5e.png>)

![](<./04-asdf.png>)
