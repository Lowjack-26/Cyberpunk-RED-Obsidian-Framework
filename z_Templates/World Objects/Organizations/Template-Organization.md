---
aliases:
tags:
  - Organization
orgLeader:
orgPartOf:
locatedIn:
orgHQ:
Source:
image:
imageToken: z_Assets/Icons/backup.svg
---

> [!caption | right wsmall]
> `INPUT[imageSuggester(optionQuery("z_Assets/Icons"), defaultValue("z_Assets/Icons/backup.svg")):imageToken]`

> # `=this.file.name` (`=this.orgType`)
>> - [c] **Location:** `=this.locatedIn` (HQ: `=this.orgHQ`)
>> - [@] **Leader:** `=this.orgLeader`
>> - [E] **Tags:** `=this.tags`
>> - [I] **Source:** `=this.Source`

# Overview


```meta-bind
INPUT[select(
option(1, Locations),
option(2, People),
option(3, Associated Orgs),
class(tabbed))]
```
>[!tabbed-box]
>> [!div]
>> ![[Locations.base#Associated]]
>
>> [!div]
>> ![[Characters.base#Members]]
>
>> [!div]
>> ![[Organizations.base#Associated]]

%% Legacy view
# Group Relations
![[Organizations.base#Associated]]

# Locations
![[Locations.base#Associated]]

# Members
![[Characters.base#Members]]
%%