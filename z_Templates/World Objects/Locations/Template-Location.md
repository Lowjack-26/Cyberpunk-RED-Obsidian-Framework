---
aliases: []
tags:
  - Location
locatedIn:
locationOwner: []
SecurityProvider: []
SecurityCode:
UtilityCode:
image:
imageToken: z_Assets/Icons/position-marker.svg
Source: []
---

> [!caption | right wsmall]
> `INPUT[imageSuggester(optionQuery("z_Assets/Icons"), defaultValue("z_Assets/Icons/position-marker.svg")):imageToken]`

> # `=this.file.name`
>> - [c] **Location:** `=this.locatedIn`
>> - [E] **Tags:** `=this.tags`
>> - [@] **Owner:** `=this.locationOwner`
>> - [~] **Security:** `=this.SecurityCode` (`=this.SecurityProvider`)
>> - [i] **Utility:** `=this.UtilityCode`
>> - [I] **Source:** `=this.Source`

# Description
{{description}}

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