<%*
const modalForm = app.plugins.plugins.modalforms?.api;
if (!modalForm) {
  new Notice("Modal Forms plugin is not enabled.");
  return;
}

const result = await modalForm.openForm("new-genericplace");
if (!result || result.status !== "ok") return;

const data = result.getData();

// Sanitize inputs
const PlaceName = String(data["PlaceName"] ?? "").trim();
const ParentTypeUpper = String(data["ParentTypeUpper"] ?? "").trim();
const LocationContainerUpper = String(data["LocationContainerUpper"] ?? "").trim();
const ParentTypeLower = String(data["ParentTypeLower"] ?? "").trim();
const LocationContainerLower = String(data["LocationContainerLower"] ?? "").trim();
const LocationUse = String(data["SelectLocationUse"] ?? "").trim();
const OwnerGroupType = String(data["OwnerGroupType"] ?? "").trim();
const LocationOwner = String(data["SelectLocationOwner"] ?? "").trim();
const LocationOwnerGroup = String(data["SelectLocationOwnerGroup"] ?? "").trim();
const SecurityProvider = String(data["SelectSecurity"] ?? "").trim();
const SecurityIntensity = String(data["SecurityIntensity"] ?? "").trim();
const SecurityCode = Number(data["SecurityCode"] ?? 0);
const UtilityCode = Number(data["UtilityCode"] ?? 0);
const Source = String(data["Source"] ?? "").trim();
const Description = String(data["EnterDescription"] ?? "").trim();

// Rename note
if (PlaceName) {
  await tp.file.rename(PlaceName);
}

// Build MyContainer link. Will default to being part of a parent city; if a Region is provided, will use that.
let LocationContainerUpperShell;
let LocationContainerCombined;
if (LocationContainerUpper) {
   LocationContainerUpperShell = `[[World/Locations/${ParentTypeUpper}/${LocationContainerUpper}|${LocationContainerUpper}]]`;
   LocationContainerCombined = `${LocationContainerUpperShell}`
}

let LocationContainerLowerShell = "";
if (LocationContainerLower) {
   LocationContainerLowerShell = `[[World/Locations/${ParentTypeLower}/${LocationContainerLower}|${LocationContainerLower}]]`;
   LocationContainerCombined = `${LocationContainerLowerShell}, (${LocationContainerUpperShell})`;
} 


// Build location owner links; uses either an individual or a group.
let LocationOwnerShell;
if (LocationOwner) {
  LocationOwnerShell = `[[World/Characters/${LocationOwner}|${LocationOwner}]]`;
} 
if (LocationOwnerGroup) {
  LocationOwnerShell = `[[World/Organizations/${OwnerGroupType}/${LocationOwnerGroup}|${LocationOwnerGroup}]]`;
} 

let SecurityProviderShell = "None";
if (SecurityProvider) {
  SecurityProviderShell = `[[World/Organizations/${SecurityProvider}|${SecurityProvider}]]`;
} 

// Write frontmatter
tR = `---
aliases:
tags:
  - Location/Area
LocationContainer: 
  - "${LocationContainerLowerShell}"
  - "${LocationContainerUpperShell}"
locationType: Area
locationUse: "${LocationUse}"
locationOwner: "${LocationOwnerShell}"
SecurityProvider:
  - "${SecurityProviderShell}"
  - "${SecurityIntensity}"
SecurityCode: "${SecurityCode}"
UtilityCode: "${UtilityCode}"
imageToken: z_Assets/Icons/modern-city.svg
Source:
  - "${Source}"
---

> [!caption | right] 
> ![[z_Assets/Icons/modern-city.svg | wsmall]]

> # ${PlaceName}
>> - [c] **Location:** ${LocationContainerCombined}
>> - [@] **Owner:** ${LocationOwnerShell}
>> - [~] **Security:** ${SecurityCode} (${SecurityProviderShell}, ${SecurityIntensity})
>> - [i] **Utility:** ${UtilityCode}
>> - [I] **Source:** ${Source}

# Description
${Description}`;
%>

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
            - list(LocationContainer).contains(this)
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
            - list(LocationContainer).contains(this)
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
            - list(LocationContainer).contains(this)
            - list(LocationContainer).length < 2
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
        - list(LocationContainer).contains(this)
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
    - '!file.tags.contains("Generic")'
    - '!file.tags.contains("Homebrew")'
formulas:
  LinkedDirectly: |
    list(LocationContainer).contains(this) 
  LinkedbyPlace: |
    list(LocationContainer).filter(
        file(value) && 
        list(file(value).properties.LocationContainer).contains(this))
        .length > 0
properties:
  file.name:
    displayName: Name
  note.charOrg:
    displayName: Affiliation
  note.charRole:
    displayName: Role
  note.LocationContainer:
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
      - LocationContainer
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
      - LocationContainer
      - charRole

```


