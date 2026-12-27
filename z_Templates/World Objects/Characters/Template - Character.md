---
tags:
  - Character/NPC
charRole:
Age: 
Gender: 
locatedIn: 
associatedGroup: 
image: z_Assets/icons/Person.svg
imageToken: z_Assets/icons/Person.svg
Source:
---

> [!infobox]+
> # `=this.file.name`
>
> > [!blank|text-center]
> > `VIEW[!\[\[{imageToken}| cover hsmall\]\]][text(renderMarkdown)]`
> > `VIEW[\[\[{image}|Full Art\]\]][text(renderMarkdown)]` ([Credit](https://www.artstation.com))
>
> ###### Basic Information
> Type |  Stat |
> ---|---|
> Home | `VIEW[{locatedIn}][text(renderMarkdown)]` |
> Group | `VIEW[{associatedGroup}][text(renderMarkdown)]` |
> Sex | `VIEW[{Gender}]` |
> Age | `VIEW[{Age}]` |

# `=this.file.name`
Lorem Ipsum

<div style="clear: both;"></div>

---

```meta-bind
INPUT[select(
option(1, Places),
option(2, People),
option(3, Organizations),
class(tabbed))]
```
>[!tabbed-box]
>> [!div]
>> ![[Locations.base#Associated|limit-base-height]]
>
>> [!div]
>> ![[Characters.base#Associated|limit-base-height]]
>
>> [!div]
>> ![[Organizations.base#Associated|limit-base-height]]

%% Old View
## Places 
![[Locations.base#Associated|limit-base-height]]

## Organizations
![[Organizations.base#Associated|limit-base-height]]

## People 
![[Characters.base#Associated|limit-base-height]]
%%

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
layout: Cyberpunk RED Full
note: 

associatedGroup: 
locatedIn:
imageToken:
charRole:

name:
StatsLine1: [INT, REF, DEX, TECH, COOL]
StatsLine2: [WILL, LUCK, MOV, BOY, EMP]
HitPoints:
DeathSave:
charReputation:

Weapon1: 
Weapon1Dmg: 
Weapon2: 
Weapon2Dmg: 
ArmorBody: 
ArmorHead: 
ArmorBodySP: 
ArmorHeadSP: 
skills:
- name: Important Skills
  desc: (Plaintext list of skills)
gear: 
- name: Cyberware
  desc: (list cyberware)
cyberware:
- name: Gear
  desc: (list gear)
notes: 
```

