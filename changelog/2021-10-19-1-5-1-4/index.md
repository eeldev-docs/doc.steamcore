---
title: SteamCore 1.5.1.4
slug: 1-5-1-4
---

## **GENERAL**

- Added two new utility functions  
  **String to** **Bytes**  
  **Bytes to String**

![](<./01-bytestostring.png>)

![](<./02-stringtobytes.png>)

## **MATCHMAKING**

- Removed **bUseLobbiesIfAvailable** parameter to “Create SteamCore Session”, the function will now use “**bUsesPresence**” instead”

## **NETWORKING**

- Fixed **ReadP2PPacket** to take in a MessageSize parameter and also use the correct channel
