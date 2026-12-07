Organizations are groups of individuals sharing a functional purpose or defined identity. 

# Properties
## aliases
Property (String List): [aliases:: ]
Alternate link names for the location, i.e. "Afterlife / The Afterlife."

## orgType
Property (String): [orgType:: ]
The type of organization. Impacts properties and listing structures.

| Category      | Use / Definition                                                                                    | Examples                                   | Don't use for...                                                                  |
| ------------- | --------------------------------------------------------------------------------------------------- | ------------------------------------------ | --------------------------------------------------------------------------------- |
| `Corporation` | An official corporation or business, regardless of size.                                            | [[Militech]], [[Arasaka]]                  | Primarily criminal organizations.<br><br>Meta Corp are Nomads.                    |
| `Government`  | Governments or institutions fulfilling government purposes                                          | [[Night City Council]], [[NUSA]], [[NCPD]] | Corporations or groups contracted for government jobs                             |
| `Gang`        | A group bound together in interest of power, territory, or identity.<br><br>As defined by NC2045.   | [[6th Street]], [[Bozos]]                  |                                                                                   |
| `Criminal`    | An extended organization whose primary function is criminal enterprise.<br><br>As defined by NC2045 | [[The Consortium]], [[El Norte Cartel]]    | Corporations that do crimes (all of them, lol). Arbitrary size cutoff from gangs. |
| `Nomad`       | Nomad nations, clans, families, etc.                                                                |                                            | Raffen Shiv are a Nomad org, but specific Raffen groups are Gangs.                |
| `Group`       | Groups that don't fall within                                                                       |                                            |                                                                                   |
## orgActivities
Property (List): [orgActivities:: ]
The function of the organization or the activities it takes part in (mostly for criminals).

## orgLeader
Property (Character Note): [orgLeader:: ]
A character (or multiple) who leads an organization, if one exists. 
* `Unknown` if a leader exists but is not known
* `None` if the organization has no distinct leader

## orgContainer
Property (Object): [orgContainer:: ]
A property that captures if an organization is subordinate to another organization, such as Puma Squad being part of Danger Gal.
* `Unknown` if the organization has a higher echelon but is not known
* `Null` if the organization is its highest echelon

## locatedIn
Property (Location Note): [locatedIn:: ]
Defines where the organization operates.  This is **not** for locations owned or operated by the organization - that relationship is captured by the location note. As a general rule of thumb, all entries should only be one tier of location ([[Location Structure#Higher locationTypes |Higher]] or [[Location Structure#Lower locationTypes |Lower]]) at the lowest level that is useful for distinction (i.e. NCPD shouldn't list all the districts of Night City, nor should NCPD be part of "NorCal").

| orgType       | Uses locationType                                     |
| ------------- | ----------------------------------------------------- |
| `Corporation` | Upper (Overall), Lower (Subsidiaries, specific teams) |
| `Government`  | Upper                                                 |
| `Criminal`    | Upper                                                 |
| `Gang`        | Lower                                                 |
| `Nomad`       | Upper (Families), Lower (Packs/Clans)                 |
| `Groups`      | Either                                                |
## orgHQ
Property (Location Note): [orgHQ:: ]
A location that is the formal headquarters of an organization, if one exists.
* "Unknown" if an organization has an HQ but it is unknown
* "None" if an organization has no headquarters 

## Source
Property (String List): [Source:: ] 
The books or sources for the full rule/setting information. Format is `Abbr pg##`. 

For title abbreviations containing a colon `:`, replace with a dash `-`, i.e. `DL-Home`.
![[Night Market Index Legend.png|587]]