---
aliases: []
tags:
  - Location/District
locatedIn: "[[Worlds/Test World/Locations/City/Test City|Test City]]"
locationType: District
locationUse:
  - Industrial
  - Residential
locationOwner:
  - "[[Test Corporation]]"
  - "[[Test District Manager]]"
SecurityProvider:
  - "[[Test Police]]"
  - Light
SecurityCode: 5
UtilityCode: 5
image:
imageToken: z_Assets/Icons/factory.svg
Source:
  - Test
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
Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.

# Locations
![[Locations.base#Located Here (All)|limit-base-height]]

# People
![[Characters.base#Located Here|limit-base-height]]

# Organizations 
![[Organizations.base#Associated|limit-base-height]]
