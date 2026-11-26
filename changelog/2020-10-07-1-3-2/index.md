---
title: SteamCore 1.3.2
slug: 1-3-2
---

## **General**

- Fixed a missing include in **NetworkingTypes.h**

## **UGC**

- Fixed a UFUNCTION meta typo in **UGCAsyncActions.h**

## **Inventory**

- Fixed **GetResultItemProperty** not returning a proper string value
- **StartUpdateProperties** did not return a **SteamInventoryUpdateHandle**
- Refactored several functions
- Renamed struct **FDeleteItemResult** to **FUGCDeleteItemResult**

## **SteamCore::Web**

## **General**

- Renamed enum **EValueType** to **ESteamValueType**
- Renamed enum **EJsonResult** to **ESteamJsonResult**
