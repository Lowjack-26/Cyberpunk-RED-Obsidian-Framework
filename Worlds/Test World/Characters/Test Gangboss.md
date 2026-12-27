---
tags:
  - Character
charRole:
charType: Boss
Age: 37
Gender:
  - Male
locatedIn:
  - "[[Worlds/Test World/Locations/Building/Test Building|Test Building]]"
associatedGroup: 
  - "[[Test Gang]]"
image: z_Assets/icons/Person.svg
imageToken: z_Assets/icons/Person.svg
Source:
---

%% 
Statsline 1: INT REF DEX TECH COOL
Statsline 2: WILL LUCK MOVE BODY EMP
%% 

> [!infobox]+
> # `=this.file.name`
>
> > [!blank|text-center]
> > `VIEW[!\[\[{imageToken}| cover hsmall\]\]][text(renderMarkdown)]`
> > `VIEW[\[\[{image}|Full Art\]\]][text(renderMarkdown)]` ([Art Credit]())
>
> ###### Basic Information
> Type |  Stat |
> ---|---|
> Home | `VIEW[{locatedIn}][text(renderMarkdown)]` |
> Group | `VIEW[{associatedGroup}][text(renderMarkdown)]` |
> Sex | `VIEW[{Gender}]` |
> Age | `VIEW[{Age}]` |

# `=this.file.name`
## Summary


## Background

<div style="clear: both;"></div>

## Places 
![[Locations.base#Associated|limit-base-height]]

## Organizations
![[Organizations.base#Associated|limit-base-height]]

## People 
![[Characters.base#Associated|limit-base-height]]

## Statblock
%% 
Statsline 1: INT REF DEX TECH COOL
Statsline 2: WILL LUCK MOVE BODY EMP

Skills, gear, and cyberware must be formatted as:
skills:
- name: Important Skills
  desc: (Plaintext list of skills)
cyberware:
- name: Cyberware
  desc: (list cyberware)
gear:
- name: Gear
  desc: (list gear)
%% 

```statblock
layout: Cyberpunk RED Simple
note: Worlds/Test World/Characters/Test Gangboss.md
name: Test Gangboss
MookStatsLine:
  - 14
  - 7
  - 8
  - 4
HitPoints: 30
DeathSave: 5
charReputation: 8
skills:
  - name: Important Skill Bases
    desc: Accounting 6, Bureaucracy 9, Riding 3
gear:
  - name: Gear
    desc: Eddies (50), Smash, Flashlight
cyberware:
  - name: Cyberware
    desc: Cybereye
notes: lorem ipsum
Weapon1: Brawling
Weapon1Dmg: 3d6
Weapon2: Pistol
Weapon2Dmg: 4d6
ArmorBody: Kevlar
ArmorBodySP: 7
ArmorHead: Kevlar
ArmorHeadSP: 7
```

