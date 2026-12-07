---
aliases:
tags:
  - Location/City
locatedIn: "[[Test Country 1]]"
locationType: City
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
%%![[ | banner]] %%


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
```base
filters:
  and:
    - file.tags.contains("Location")
    - '!file.tags.contains("Homebrew")'
    - '!file.tags.contains("Generic")'
properties:
  file.name:
    displayName: Name
  note.SecurityRating:
    displayName: Security Rating
  note.locationType:
    displayName: Location Type
  note.locationOwner:
    displayName: Owner / Operator
views:
  - type: cards
    name: Locations
    filters:
      and:
        - file.inFolder("World")
        - and:
            - list(locatedIn).contains(this)
            - list(locatedIn).length < 2
    order:
      - file.name
      - locationOwner
    cardSize: 180
    image: note.imageToken
    imageAspectRatio: 0.5
    imageFit: contain
  - type: cards
    name: All Sublocations
    filters:
      and:
        - file.inFolder("World")
        - list(locatedIn).contains(this)
    order:
      - file.name
      - locationOwner
      - SecurityRating
    cardSize: 180
    image: note.imageToken
    imageAspectRatio: 0.5
    imageFit: contain
  - type: table
    name: Locations (Table)
    filters:
      and:
        - file.inFolder("World")
        - and:
            - list(locatedIn).contains(this)
            - list(locatedIn).length < 2
    order:
      - file.name
      - locationOwner
      - SecurityRating
    sort:
      - property: file.name
        direction: DESC
    columnSize:
      file.name: 182
  - type: table
    name: All Sublocations (Table)
    filters:
      and:
        - file.inFolder("World")
        - list(locatedIn).contains(this)
    order:
      - file.name
      - locationOwner
      - SecurityRating
    sort:
      - property: file.name
        direction: DESC
    columnSize:
      file.name: 182

```

# People
```base
filters: 
	and:
		- file.hasTag("Category/Character")
	    - '!file.tags.contains("Homebrew")'
	    - '!locationType.contains("Generic")'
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
        - file.inFolder("World")
        - or:
            - formula.LinkedDirectly
            - formula.LinkedbyPlace
    order:
      - file.name
      - locatedIn
      - charRole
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

```


