Items in this folder represent distinct, clearly-bounded physical locations that can be defined as a place or zone on a map.

# Properties
## aliases
**Type:** String List
Alternate link names for the location, i.e. "Afterlife / The Afterlife."

## locatedIn
**Type:** Object (Location Object)
"Where is this?" Defines the *next highest* `Location` object that the given location is part of. In general, this means moving up the ladder `locationTypes`, i.e. a shop (place) is inside a building, which is inside a neighborhood (area), which inside a District, etc. There may be some edge cases where Places are located inside other Places ("Doc's Office is inside Doc's Shop"), Areas are inside of Buildings ("The Central Arena" is inside "The Coliseum"), or other tier-jumping associations.

It is important that there be **no more than one** object in this field. Best case, it breaks certain views and formulas. Worst case, you cause a recursion loop that will crash Obsidian.

Not used by Generic Locations.

## locationType
**Type:** String List
This defines the taxonomical type of the location. 

The template for new locationTypes is reflected by subfolders within `$WorldModule/Locations`, so any custom locationType should be reflected with its own subfolder using a title that exactly matches the value. For instance, if you have a new locationType "Space Station," it should be in "Locations/Space Station", not "Location/Space Stations".

### Higher locationTypes
These are broader geographic boundaries used as containers for more distinct locations.

| Category   | Use / Definition                                     | Examples                                             | Don't use for...                                 |
| ---------- | ---------------------------------------------------- | ---------------------------------------------------- | ------------------------------------------------ |
| `Country`  | Countries or similar <u>geographic</u> jurisdictions | [[NUSA]], [[NorCal]], [[Japan]]                      | Nomad Nations (use Organizations)                |
| `Region`   | Broad geographic areas. Can span multiple countries. | [[Pacific]], [[Mojave Desert]],                      | Areas of influence or operation (not  locations) |
| `City`     | Any city, town, or settlement                        | [[Night City]], [[Las Vegas]], Reclaimer settlements | Sub-divisions of a city (use District)           |
| `District` | A defined borough or section of a city.              | [[Watson Development]] (NC), [[The Strip]] (Vegas)   | Informal partitions or neighborhoods (use Areas) |
### Lower locationTypes
These are more discrete locations where people, places, and things can actually be "in" meaningfully. 

| Category        | Use / Definition                                                                                                   | Examples                                                                                                                                                         | Don't use for...                                                                                       |
| --------------- | ------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| `Area`          | A bounded area containing multiple functionally-linked but distinct structures or partitions.                      | [[Woodland Park]] (neighborhood), [[Woodchipper's Market]] (market with distinct stalls), [[Pol-Bud Cement Factory]] (a factory complex with multiple buildings) | Things contained in an overarching structure (Building), larger areas with no functional link (Region) |
| `Building`      | A single building or structure.                                                                                    | [[Forlorn Hope]], [[Megabuilding H10]], [[Burning Bright Bodega]]                                                                                                | Campuses or multi-building locations (Areas), or buildings "inside" of other buildings (Places)        |
| `Place`         | Any location that does not fall in another category but has a defined, permanent location on a map.                | The ground floor of the [[Forlorn Hope]], a conapt inside [[Megabuilding H10]], one stall at [[Woodchipper's Market]]                                            | One-off locations (Generic Place)                                                                      |
| `Generic Place` | An "instanced" location for random encounters and reusable assets, or which cannot be put at a set of coordinates. | A generic Oasis; a stretch of road; a nondescript patch of the Badlands                                                                                          | Any place you want the ability to revisit with continuity, OR any place inside of a non-generic place. |


## locationUse
**Type:** String List
These categories define what a location is *used* for. The functional categories provided here are derived from [[Night City 2045]] and are hard-coded into existing table views. Multiple categories are supported, and you can add your own freely without breaking anything (though you'll have to set up your own filters to process them).

Subtypes of `locationUse` should be formatted as `locationUse/Subtype` Filters referencing this property should use `contains()` for this reason.

| Value                    | Notes                                   |
| ------------------------ | --------------------------------------- |
| Medical                  |                                         |
| - Clinic                 | For formal medical centers and services |
| - Ripperdoc              | For... less formal medical services     |
| Shops                    |                                         |
| - Armor                  |                                         |
| - Bodegas                | For general goods                       |
| - Clothing               |                                         |
| - Drugs                  |                                         |
| - Cyberware              |                                         |
| - Technology             |                                         |
| - Weapons                |                                         |
| Security                 |                                         |
| Business                 |                                         |
| Recreation               |                                         |
| - Bar-Club               |                                         |
| - Brothels & Strip Clubs |                                         |
| - Casinos                |                                         |
| - Braindance             |                                         |
| - Racing                 |                                         |
| Industrial               |                                         |
| Transportation           |                                         |

## locationOwner
**Type:** Object (Character, Organization) / String ("Public"); can be list
Defines who owns, operates, or otherwise controls a location. 
- Should be a linked reference to a person or organization. 
- `Public` for locations with no owner.

## SecurityCode
**Type:** Integer
Defines the security response code for the area, using rules defined in [[Night City 2045]].

## SecurityProvider
**Type:** Object List (Organization, Level)
Identifies the security provider for the area, using rules defined in [[Night City 2045]]. A list with two elements, the first is a link to a security organization, the second is the response level.

## UtilityCode
**Type:** Integer
Defines the utility reliability code for the area, using rules defined in [[Night City 2045]].

## Source
**Type:** String List
The books or sources for the full rule/setting information. Format is `Abbr pg##`. 

For title abbreviations containing a colon `:`, replace with a dash `-`, i.e. `DL-Home`.
![[Night Market Index Legend.png|587]]

For homebrew, format is `Homebrew`, `Title (Author)`, i.e. "Homebrew: RED Radiation (Lowjack)" or "Homebrew: Corgopolis 2077 Collection v3"

## image
**Type:** String (file path)
For large art of the location, if any exists.

Use the filepath from the vault folder (Right Click file -> Copy Path -> From Vault Folder). Conventionally, this should be `z_Assets/Images/$LocationName_Context.png`

## imageToken
**Type:** String (file path)
A string pointing to the icon for the image location. This will be the image used for any Card views or external references. 

Use the filepath from the vault folder (Right Click file -> Copy Path -> From Vault Folder). Conventionally, this should be `z_Assets/Images/$LocationName_Token.png`