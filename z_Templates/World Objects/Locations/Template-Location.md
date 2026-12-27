---
aliases: []
tags:
  - Location
locatedIn:
locationUse: []
locationOwner: []
SecurityProvider: []
SecurityCode:
UtilityCode:
image:
imageToken: z_Assets/Icons/position-marker.svg
Source: []
---

> [!caption | right wsmall]
>  `INPUT[imageSuggester(optionQuery("z_Assets/Icons"),optionQuery("z_Assets/Logos"), defaultValue("z_Assets/Icons/position-marker.svg")):imageToken]`

> # `=this.file.name`
>> - [c] **Location:** `=this.locatedIn`
>> - [E] **Use:** `=this.locationUse`
>> - [@] **Owner:** `=this.locationOwner`
>> - [~] **Security:** `=this.SecurityCode` (`=this.SecurityProvider`)
>> - [i] **Utility:** `=this.UtilityCode`
>> - [I] **Source:** `=this.Source`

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
{{description}}

%% Old Format
# Locations
![[Locations.base#Located Here (All)|limit-base-height]]

# People
![[Characters.base#Located Here|limit-base-height]]

# Organizations 
![[Organizations.base#Associated|limit-base-height]]
%%