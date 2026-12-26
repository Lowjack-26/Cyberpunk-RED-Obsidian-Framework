# Properties
## aliases
List (Strings)
Alternate link names for the location, i.e. "Afterlife / The Afterlife."

## Tags
See [[Tag Structure#Characters]] for identity, difficulty and shared subjects.
- `#Character/PC` or `#Character/NPC`
- For NPCs with a known tier, choose one
	- `#Everyday`
	- `#Mook`
	- `#LT`
	- `#Miniboss`
	- `#Boss`
- `#Hardened`, for qualifying PCs or NPCs
- `#Generic`, if generic
- `#Homebrew` if homebrew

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

# Fantasy Statblock Properties
The following properties are primarily used for the Fantasy Statblocks plugin. Naming conventions and values are required by the *Cyberpunk RED Full* and *Cyberpunk Red Simple* statblocks in this vault.

## StatsLine1 and StatsLine2
**Type:** Number List
List of STAT values.
- StatsLine1: INT, REF, DEX, TECH, COOL 
- StatsLine2: WILL, LUCK, MOVE, BODY, EMP 

## CombatNumber 
**Type:** Number

## charReputation 
**Type:** Number
Overall reputation value used for Facedowns and recognition.

## HitPoints
**Type:** Number
Maximum hitpoints

## SeriouslyWounded
**Type:** Number
The HitPoint threshold for the Seriously Wounded injury state. 

## DeathSave
**Type:** Number

## charBodyArmor and charHeadArmor
**Type:** String
The name of the armor being worn by the character, i.e. "Light Armorjack" or "Kevlar." 

## charBodySP and charHeadSP
**Type:** Number
The SP rating of the armor worn on the body/head, respectively.

## Weapon1
**Type:** String 
The name of an attack a character may use, such as "Shotgun" or "Unarmed Brawling." Up to three attacks supported per sheet by default.

## WeaponDmg1
**Type:** String (`Nd6`)
The Nd6 damage of the attack from Weapon1.

## Weapon1Note
**Type:** String
Any notes or qualifiers that would be necessary on the statblock summary, such as "+1 to attack" or "Ablates 2 SP on hit."