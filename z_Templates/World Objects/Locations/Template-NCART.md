---
aliases: []
tags:
  - Location
locatedIn: 
locationUse:
  - Transportation/NCART
locationOwner:
  - "[[NCART]]"
ncartLine: []
locationConnections: []
SecurityProvider: []
SecurityCode:
UtilityCode:
image:
imageToken: z_Assets/Icons/subway-train.svg
Source:
---

%% Infobox %%
> [!caption | right wsmall]
> `VIEW[{imageToken}][image]`

> # `=this.file.name`
>> - [c] **Location:** `=this.locatedIn`
>> - [E] **Use:** `=this.locationUse`
>> - [d] **Line:** `=this.ncartLine` 
>> - [>] **Connections:** `=this.locationConnections`
>> - [~] **Security:** `=this.SecurityCode` (`=this.SecurityProvider`)
>> - [i] **Utility:** `=this.UtilityCode`

---

```meta-bind
INPUT[select(
option(1, Locations),
option(2, People),
option(3, Organizations),
class(tabbed))]
```
>[!tabbed-box]
>> [!div]
>> ![[Locations.base#Located Here (Direct)|limit-base-height]]
>
>> [!div]
>> ![[Characters.base#Located Here|limit-base-height]]
>
>> [!div]
>> ![[Organizations.base#Associated|limit-base-height]]

# Description
Insert description here


%% Old Format
# Locations
![[Locations.base#Located Here (All)|limit-base-height]]

# People
![[Characters.base#Located Here|limit-base-height]]

# Organizations 
![[Organizations.base#Associated|limit-base-height]]
%%