---
aliases: []
tags:
  - Location/Place
locatedIn: "[[Test Building 1|Test Building 1]]"
locationType: Place
locationUse:
  - Braindance
locationOwner:
  - "[[Worlds/Baseline/Organizations/Test Organization|Test Organization]]"
  - "[[Worlds/Homebrew World/Characters/Amanda Van Holden|Amanda Van Holden]]"
SecurityProvider:
  - "[[Worlds/Baseline/Organizations/Test Organization|Test Organization]]"
  - Hardened Medium
SecurityCode: 7
UtilityCode: 3
imageToken: z_Assets/Icons/hypodermic-test.png
Source:
  - Test 1
---

> [!caption | right wsmall]
> `INPUT[imageSuggester(optionQuery("z_Assets/Icons"), defaultValue("z_Assets/Icons/modern-city.svg")):imageToken]`

> # `=this.file.name`
>> - [c] **Location:** `=this.locatedIn`
>> - [E] **Use:** `=this.locationUse`
>> - [@] **Owner:** `=this.locationOwner`
>> - [~] **Security:** `=this.SecurityCode` (`=this.SecurityProvider`)
>> - [i] **Utility:** `=this.UtilityCode`
>> - [I] **Source:** `=this.Source`

# Description

This is a location generated in 30 seconds

# Points of Interest

![[Locations.base]]

# People

![[Characters.base]]