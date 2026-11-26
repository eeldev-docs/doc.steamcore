---
title: SteamCore 1.5.0.2
slug: 1-5-0-2
---

## **GENERAL**

- New bonus example: [**Password protecting your games**](<https://eeldev.com/index.php/docs/steamcore/bonus-examples/password-your-game/>)

## **MATCHMAKING SERVERS**

- Added a Timeout value to the **RequestInternetServerList** function
- Added a “**OnRefreshCompleted**” callback

![](<./01-screenshot-2021-07-17-135631.jpg>)

- New function: **ReleaseRequest**  
  [https://partner.steamgames.com/doc/api/ISteamMatchmakingServers#ReleaseRequest](<https://partner.steamgames.com/doc/api/ISteamMatchmakingServers#ReleaseRequest>)

```
Releases the asynchronous server list request object and cancels any pending query on it if there's a pending query in progress.

The RefreshComplete callback will not be posted when request is released.
```

- New function: **CancelQuery**  
  [https://partner.steamgames.com/doc/api/ISteamMatchmakingServers#CancelQuery](<https://partner.steamgames.com/doc/api/ISteamMatchmakingServers#CancelQuery>)

```
Cancel an outstanding server list request.
You should call this to cancel any in-progress requests before destructing a callback object that may have been passed
to one of the below request calls. Not doing so may result in a crash when a callback occurs on the destructed object.
Canceling a query does not release the allocated request handle. The request handle must be released using ReleaseRequest.
```
