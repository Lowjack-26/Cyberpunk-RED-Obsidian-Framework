Organizations are groups of individuals sharing a functional purpose or defined identity. 

# Properties
## aliases
**Type:** String List
Alternate link names for the location, i.e. "Afterlife / The Afterlife."

## Tags:
Organizations have these tags:
- `#Organization/(type)`, as listed in ![[#orgType]].
- Activities, as defined in ![[Tag Structure]]

## orgType
Choose one structural tag using the category below, for example `#Organization/Gang`. See [[Tag Structure#Organizations]].

| Category      | Use / Definition                                                                                    | Examples                                   | Don't use for...                                                                  |
| ------------- | --------------------------------------------------------------------------------------------------- | ------------------------------------------ | --------------------------------------------------------------------------------- |
| `Corporation` | An official corporation or business, regardless of size.                                            | [[Militech]], [[Arasaka]]                  | Primarily criminal organizations.<br><br>Meta Corp are Nomads.                    |
| `Government`  | Governments or institutions fulfilling government purposes                                          | [[Night City Council]], [[NUSA]], [[NCPD]] | Corporations or groups contracted for government jobs                             |
| `Gang`        | A group bound together in interest of power, territory, or identity.<br><br>As defined by NC2045.   | [[6th Street]], [[Bozos]]                  |                                                                                   |
| `Criminal`    | An extended organization whose primary function is criminal enterprise.<br><br>As defined by NC2045 | [[The Consortium]], [[El Norte Cartel]]    | Corporations that do crimes (all of them, lol). Arbitrary size cutoff from gangs. |
| `Nomad`       | Nomad nations, clans, families, etc.                                                                |                                            | Raffen Shiv are a Nomad org, but specific Raffen groups are Gangs.                |
| `Group`       | Other groups, such as neighborhood associations                                                                       |                                            |                                                                                   |
## orgActivities
Use shared subject tags such as `#Medical` or `#Extortion`. Repeat the selected activities on the **Activities** line as clickable tags. See [[Tag Structure#Activities and specialties]] and [[Tag Structure#Infoboxes]].

## orgLeader
**Type:** `Character` Object
A character (or multiple) who leads an organization, if one exists. 
* `Unknown` if a leader exists but is not known
* `"None"` if the organization has no distinct leader

## orgPartOf
**Type:** `Organization` Object
A property that captures if an organization is subordinate to another organization, such as Puma Squad being part of Danger Gal.

## locatedIn
**Type:** `Location` Object
Defines where the organization operates.  This is **not** for locations owned or operated by the organization - that relationship is captured by the location note. As a general rule of thumb, all entries should only be one tier of location ([[Location Structure#Higher locationTypes |Higher]] or [[Location Structure#Lower locationTypes |Lower]]) at the lowest level that is useful for distinction (i.e. NCPD shouldn't list all the districts of Night City, nor should NCPD be operating in "NorCal").

| orgType       | Uses locationType                                     |
| ------------- | ----------------------------------------------------- |
| `Corporation` | Upper (Overall), Lower (Subsidiaries, specific teams) |
| `Government`  | Upper                                                 |
| `Criminal`    | Upper                                                 |
| `Gang`        | Lower                                                 |
| `Nomad`       | Upper (Families), Lower (Packs/Clans)                 |
| `Groups`      | Either                                                |

## orgHQ
**Type:** `Location` Object
A location that is the formal headquarters of an organization, if one exists.
* "Unknown" if an organization has an HQ but it is unknown
* "None" if an organization has no headquarters 

## Source
**Type:** String List
The books or sources for the full rule/setting information. Format is `Abbr pg##`. 

For title abbreviations containing a colon `:`, replace with a dash `-`, i.e. `DL-Home`.
![[Night Market Index Legend.png|587]]