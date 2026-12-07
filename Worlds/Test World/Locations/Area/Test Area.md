---
aliases:
tags:
  - Location/Area
locatedIn:
  - "[[Test District|Test District 1]]"
locationType: Area
locationUse: Night Market
locationOwner:
SecurityProvider:
  - "[[Worlds/Baseline/Organizations/Test Organization|Test Organization]]"
  - Medium
SecurityCode: "1"
UtilityCode: "2"
imageToken: z_Assets/Icons/modern-city.svg
Source:
  - "3"
---

> [!caption | right] 
> ![[z_Assets/Icons/modern-city.svg | wsmall]]

> # Test Area
>> - [c] **Location:** [[Test District|Test District 1]]
>> - [@] **Owner:** undefined
>> - [~] **Security:** 1 ([[Worlds/Baseline/Organizations/Test Organization|Test Organization]], Medium)
>> - [i] **Utility:** 2
>> - [I] **Source:** 3


# Description
Insert description here

# Points of Interest
Insert filter/view instructions here
```base
filters:
  and:
    - file.tags.contains("Location")
    - '!file.hasTag("Generic")'
    - '!file.tags.contains("Homebrew")'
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
        - or:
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
Insert filter/view instructions here
```base
filters:
  and:
    - file.hasTag("Category/Character")
    - '!file.hasTag("Generic")'
    - '!file.tags.contains("Homebrew")'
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


