---
title: SteamCore 1.18
slug: 1-18
---

- Deprecated **GetIdentifier** function for SteamID
- Deprecated **GetIdentifier** function for SteamGameID
- Fixed **UGC** enum comments
- Fixed conversion type errors (**TCHAR\_TO\_UTF8** -&gt; **UTF8\_TO\_TCHAR**)

![](<./01-2691672da809c01a42803f3832ed33c9.png>)

![](<./02-f759805b04227aaa57ddfccc2c41b0b9.png>)

#### **SteamUtilities**

- Added **MakeSteamID** Native Function
- Added **MakeSteamGameID** Native Function
- Added **MakePublishedFileID**Native Function
- Added **MakeUGCHandle** Native Function
- Added **MakeInventoryUpdateHandle** Native Function
- Added **MakeTicketHandle** Native Function
- Added **BreakSteamID** Native Function
- Added **BreakSteamGameID** Native Function
- Added **BreakPublishedFileID** Native Function
- Added **BreakUGCHandle** Native Function
- Added **BreakInventoryUpdateHandle** Native Function
- Added **BreakTicketHandle** Native Function
- Added **IsUsingP2PRelays** function (ue 4.24+)
- Added **GetHostPingData** function (ue 4.24+)
- Added **GetPingFromHostData** function (ue 4.24+)
- Added **IsRecalculatingPing** function (ue 4.24+)  

  *Ping functions are for the SteamSockets NetDriver ONLY*

![](<./03-a1f20c6871868f8ae5ba8f2aa0a953e7.png>)

![](<./04-bf782d3962165f44cfced480d869c242.png>)

Special thanks to *ROJO* on discord for suggesting these changes

#### **GameServer**

- Fixed crash if **SteamGameServer()** interface is not available

#### **UGC**

- Added Async function for **DownloadItem**

![](<./05-db6d6e03b3859a0c6e1eca7ccb834d3f.png>)

#### **Screenshots**

- Screenshot functions are now static

![](<./06-84f567ee20e363dbaf0802eacd54c725.png>)

#### **MatchmakingServers**

- Changed ServerRule delegate callback data to an array of **FGameServerRule**
- ServerRules function parameter **port** renamed to **queryPort**
- ServerRules function returns an array of **FGameServerRule**
- Fixed **FGameServerRule** data conversion
- **RequestInternetServerList** has an option to filter out non responsive servers
- **RequestInternetServerList** now returns an array of servers rather than per result callback
- Added Filtering Options to **RequestServers**

![](<./07-f66cf757abd6644bd7c857c033851fb8.png>)

#### **ServerFilter Class**

![](<./08-construct.png>)

Added a new **ServerFilter** object class that can be constructed at Runtime. This object can be passed into the “**RequestServer**” function to filter out server results
