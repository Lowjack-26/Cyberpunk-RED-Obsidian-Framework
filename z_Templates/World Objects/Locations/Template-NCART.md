---
aliases:
tags:
  - Category/Location
locationContainer: "[[Test District]]"
locationType:
  - Building
locationUse:
  - Transportation
locationOwner:
  - "[[NCART]]"
SecurityCode:
SecurityProvider:
  - 
UtilityCode:
Source:
  - 
imageToken:
---

<%*
const modalForm = app.plugins.plugins.modalforms?.api;
if (!modalForm) {
  new Notice("Modal Forms plugin is not enabled.");
  return;
}

const result = await modalForm.openForm("New-GenericPlace");
if (!result || result.status !== "ok") return;

const data = result.getData();

const placeName = String(data["SelectPlaceName"] ?? "").trim();
const regionName = String(data["SelectRegion"] ?? "").trim();
const category = String(data["SelectCategory"] ?? "").trim();

// Rename note
if (hubName) {
  await tp.file.rename(hubName);
}

// Build MyContainer link
let myContainerValue = "None";
if (regionName) {
  myContainerValue = `[[2-World/Regions/${regionName}|${regionName}]]`;
}

// Write frontmatter
tR = `---
alises:
tags:
  - Category/Location
  - "${NCARTline}"
locationType: "${locationType}$"
locationUse: 
  - Transportation
locationOwner: "[[NCART]]"
SecurityCode: "${SecurityCode}"
SecurityProvider: "${SecurityProvider}"
UtilityCode: "${}"
MyCategory: "${category}"
obsidianUIMode: preview
image: "Zelkor's Ferry.png"
---
`;
%>



%% Infobox %%
> [!caption | right] 
> ![[z_Assets/Icons/subway-train.svg | wsmall]] 

> # `=this.file.name`
>> - [c] **Location:** `=this.locationContainer`
>> - [d] **Line:** `=this.locationUse` 
>> - [>] **Connections:** `=this.locationOwner`
>> - [~] **Security:** `=this.SecurityCode` (`=this.SecurityProvider`)
>> - [i] **Utility:** `=this.UtilityCode`


---

# Description
Insert description here

# Points of Interest
```base
filters:
  and:
    - file.tags.contains("Category/Location")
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
        - file.inFolder("2. World")
        - and:
            - list(locationContainer).contains(this)
            - list(locationContainer).length < 2
    order:
      - file.name
      - locationOwner
    cardSize: World
    image: note.imageToken
    imageAspectRatio: 0.5
    imageFit: contain
  - type: cards
    name: All Sublocations
    filters:
      and:
        - file.inFolder("2. World")
	    - list(locationContainer).contains(this)
    order:
      - file.name
      - locationOwner
      - SecurityRating
    cardSize: World
    image: note.imageToken
    imageAspectRatio: 0.5
    imageFit: contain
  - type: table
    name: Locations (Table)
    filters:
      and:
        - file.inFolder("2. World")
        - and:
            - list(locationContainer).contains(this)
            - list(locationContainer).length < 2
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
        - file.inFolder("2. World")
	    - list(locationContainer).contains(this)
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
    list(locationContainer).contains(this) 
  LinkedbyPlace: |
    list(locationContainer).filter(
        file(value) && 
        list(file(value).properties.locationContainer).contains(this))
        .length > 0
properties:
  file.name:
    displayName: Name
  note.charOrg:
    displayName: Affiliation
  note.charRole:
    displayName: Role
  note.locationContainer:
    displayName: Location
views:
  - type: cards
    name: Everyone - Cards
    filters:
      and:
        - file.inFolder("2. World")
        - or:
            - formula.LinkedDirectly
            - formula.LinkedbyPlace
    order:
      - file.name
      - locationContainer
      - charRole
    image: note.imageToken
    imageAspectRatio: 1
    cardSize: 150
    imageFit: contain
    
  - type: table
    name: Everyone - Table
    filters:
      and:
        - file.inFolder("2. World")
        - or:
            - formula.LinkedDirectly
            - formula.LinkedbyPlace
    order:
      - file.name
      - locationContainer
      - charRole

```


