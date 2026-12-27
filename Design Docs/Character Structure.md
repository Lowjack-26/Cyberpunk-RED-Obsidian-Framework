# Properties
## aliases
**Type:** String list
Alternate link names for the location, i.e. "Afterlife / The Afterlife." Used by Obsidian wikilinks.

## Tags
Character notes should have the following tags:
- `#Character/PC` or `#Character/NPC`
- For NPCs with a known tier, choose one
	- `#Everyday`
	- `#Mook`
	- `#LT`
	- `#Miniboss`
	- `#Boss`
- `#Hardened`, for qualifying PCs or NPCs
- `#Generic`, if generic
- `#Homebrew`, if homebrew

# charRole
**Type:** String List
Character Role and Level, if any, i.e. "Media 4" or "Solo 5." Each role and level should be a single string on the list.

## Age 
**Type:** Number

## Gender 
**Type:** String

## locatedIn
**Type:** Object List (`Location`)
Defines where the character is in the world. 
* Keep references to the lowest level Location Type possible ("City Hall" instead of "The Glen")
* Keep references to *relevant* locations to the character (home, place of business), not everywhere they have a link to (codify that in their description).

## associatedGroup
**Type:** Object List (`Organization`)
Defines the organizations the character is affiliated with.

## image
**Type:** String (Vault Filepath)
A full image of the character, if any exists.

Use the filepath from the vault folder (Right Click file -> Copy Path -> From Vault Folder). Conventionally, this should be `z_Assets/Portraits/$CharacterName.png` 

## imageToken
**Type:** String (Vault Filepath)
The image that should be used for a character's token art. If using `image`, this should be a cropped headshot of that full-resolution image.

Use the filepath from the vault folder (Right Click file -> Copy Path -> From Vault Folder). Conventionally, this should be `z_Assets/Portraits/$CharacterName_token.png`

## Source
**Type:** String
The books or sources for the full rule/setting information. Format is `Abbr pg##`. 

For title abbreviations containing a colon `:`, replace with a dash `-`, i.e. `DL-Home`.
![[Night Market Index Legend.png|587]]