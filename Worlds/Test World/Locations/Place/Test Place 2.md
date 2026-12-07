---
aliases: []
tags:
  - Location/Place
locatedIn: "[[Test Building 1|Test Building 1]]"
locationType: Place
locationUse:
  - Medical
locationOwner:
  - "[[Worlds/Baseline/Organizations/Test Organization|Test Organization]]"
  - "[[Worlds/Baseline/Characters/Test Character 1|Test Character 1]]"
SecurityProvider:
  - "[[Worlds/Baseline/Organizations/Test Organization|Test Organization]]"
  - Hardened Heavy
SecurityCode: 9
UtilityCode: 1
imageToken: z_Assets/Icons/modern-city.svg
Source:
  - Test 1
---

> [!caption | right]
> `INPUT[imageSuggester(optionQuery("z_Assets/Icons"), defaultValue("z_Assets/Icons/modern-city.svg")):imageToken]`

> # `=this.file.name`
>> - [c] **Location:** `=this.locatedIn`
>> - [E] **Use:** `=this.locationUse`
>> - [@] **Owner:** `=this.locationOwner`
>> - [~] **Security:** `=this.SecurityCode` (`=this.SecurityProvider`)
>> - [i] **Utility:** `=this.UtilityCode`
>> - [I] **Source:** `=this.Source`

# Description

This is a new location!

# Points of Interest

![[Locations.base]]

# People

![[Characters.base]]