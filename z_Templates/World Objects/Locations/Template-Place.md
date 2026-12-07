---
aliases: []
tags:
  - Location/Place
locatedIn: 
locationType: Place
locationUse: 
locationOwner: 
SecurityProvider: 
SecurityCode: 
UtilityCode: 
imageToken: z_Assets/Icons/position-marker.svg
Source: 
---

> [!caption | right]
> `INPUT[imageSuggester(optionQuery("z_Assets/Icons"), defaultValue("z_Assets/Icons/modern-city.svg")):imageToken]`

> # `=this.file.name`
>> - [c] **Location:** `=this.locatedIn`
>> - [E] **Type:** `=this.locationType`
>> - [E] **Use:** `=this.locationUse`
>> - [@] **Owner:** `=this.locationOwner`
>> - [~] **Security:** `=this.SecurityCode` (`=this.SecurityProvider`)
>> - [i] **Utility:** `=this.UtilityCode`
>> - [I] **Source:** `=this.Source`

# Description

{{description}}

# Points of Interest

![[Locations.base]]

# People

![[Characters.base]]