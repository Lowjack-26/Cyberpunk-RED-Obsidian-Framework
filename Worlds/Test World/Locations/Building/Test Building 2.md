---
aliases:
tags:
  - Location/Building
locationType: Building
locatedIn: "[[Test Area 1]]"
locationUse:
locationOwner:
  - 
SecurityCode:
SecurityProvider:
  - 
  - 
UtilityCode:
Source:
imageToken:
---
%% Banner image %%

%% Infobox %%
> [!caption | right] 
> ![[z_Assets/Icons/modern-city.svg | wsmall]]
> Caption for token image 

> # `=this.file.name`
>> - [c] **Location:** `=this.locatedIn`
>> - [E] **Type:** `=this.locationUse` 
>> - [@] **Owner:** `=this.locationOwner`
>> - [~] **Security:** `=this.SecurityCode` (`=this.SecurityProvider`)
>> - [i] **Utility:** `=this.UtilityCode`
>> - [I] **Source:** `=this.Source` 

---

# Description
Insert description here

# Points of Interest
![[Locations.base]]

# People
```base
filters:
  and:
    - file.hasTag("Category/Character")
formulas:
  LinkedDirectly: |
    list(locatedIn).contains(this) 
  LinkedbyPlace: |
    list(locatedIn).filter(
        file(value) && 
        list(file(value).properties.locatedIn).contains(this))
        .length > 0
properties:
  file.name:
    displayName: Name
  note.charOrg:
    displayName: Affiliation
  note.charRole:
    displayName: Role
  note.locatedIn:
    displayName: Location
views:
  - type: cards
    name: Everyone - Cards
    filters:
      and:
        - file.inFolder("World/")
        - or:
            - formula.LinkedDirectly
            - formula.LinkedbyPlace
    order:
      - file.name
      - locatedIn
      - charRole
      - formula.LinkedbyPlace
      - formula.LinkedDirectly
    image: note.imageToken
    imageAspectRatio: 1
    cardSize: 150
    imageFit: contain
  - type: table
    name: Everyone - Table
    filters:
      and:
        - file.inFolder("World")
        - or:
            - formula.LinkedDirectly
            - formula.LinkedbyPlace
    order:
      - file.name
      - locatedIn
      - charRole
  - type: list
    name: Mentions
    filters:
      and:
        - file.inFolder("World")
        - file.hasLink(this.file)
    order:
      - file.name
      - locatedIn
      - charRole
      - file.backlinks

```


