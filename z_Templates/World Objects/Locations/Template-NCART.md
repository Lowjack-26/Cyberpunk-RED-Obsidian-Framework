---
aliases: []
tags:
  - Location
  - Transportation/NCART
locatedIn: 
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
>> - [E] **Tags:** `=this.tags`
>> - [d] **Line:** `=this.ncartLine` 
>> - [>] **Connections:** `=this.locationConnections`
>> - [~] **Security:** `=this.SecurityCode` (`=this.SecurityProvider`)
>> - [i] **Utility:** `=this.UtilityCode`

---

# Description
Insert description here

```meta-bind
INPUT[select(
option(1, Locations),
option(2, People),
option(3, Organizations),
class(tabbed))]
```
>[!tabbed-box]
>> [!div]
>> ![[Locations.base#Located Here (All)]]
>
>> [!div]
>> ![[Characters.base#Located Here]]
>
>> [!div]
>> ![[Organizations.base#Associated]]

%% Old Format
# Locations
![[Locations.base#Located Here (All)]]

# People
![[Characters.base#Located Here]]

# Organizations 
![[Organizations.base#Associated]]
%%