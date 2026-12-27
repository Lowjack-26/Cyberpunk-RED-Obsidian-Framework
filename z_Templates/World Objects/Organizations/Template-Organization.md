---
aliases:
tags:
  - Organization
orgActivities: []
orgLeader:
orgPartOf:
locatedIn:
orgHQ:
Source:
image:
imageToken: z_Assets/Icons/backup.svg
---

> [!caption | right wsmall]
>  `INPUT[imageSuggester(optionQuery("z_Assets/Icons"),optionQuery("z_Assets/Logos"), defaultValue("z_Assets/Icons/position-marker.svg")):imageToken]`

> # `=this.file.name`
>> - [c] **Location:** `=this.locatedIn` (HQ: `=this.orgHQ`)
>> - [@] **Leader:** `=this.orgLeader`
>> - [d] **Activities:** `=this.orgActivities`
>> - [I] **Source:** `=this.Source`

<div style="clear: both;"></div>

---

```meta-bind
INPUT[select(
option(1, Locations),
option(2, People),
option(3, Associated Orgs),
class(tabbed))]
```
>[!tabbed-box]
>> [!div]
>> ![[Locations.base#Associated|limit-base-height]]
>
>> [!div]
>> ![[Characters.base#Members|limit-base-height]]
>
>> [!div]
>> ![[Organizations.base#Associated|limit-base-height]]

# Overview

%% Legacy view
# Group Relations
![[Organizations.base#Associated|limit-base-height]]

# Locations
![[Locations.base#Associated|limit-base-height]]

# Members
![[Characters.base#Members|limit-base-height]]
%%
