---
aliases: []
tags:
  - Location
locatedIn:
locationType:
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
> `INPUT[imageSuggester(optionQuery("z_Assets/Icons"), defaultValue("z_Assets/Icons/position-marker.svg")):imageToken]`

> # `=this.file.name`
>> - [c] **Location:** `=this.locatedIn`
>> - [E] **Use:** `=this.locationUse`
>> - [@] **Owner:** `=this.locationOwner`
>> - [~] **Security:** `=this.SecurityCode` (`=this.SecurityProvider`)
>> - [i] **Utility:** `=this.UtilityCode`
>> - [I] **Source:** `=this.Source`

# Description
{{description}}

# Locations
![[Locations.base#Located Here (All)]]

# People
![[Characters.base#Located Here]]

# Organizations 
![[Organizations.base#Associated]]
