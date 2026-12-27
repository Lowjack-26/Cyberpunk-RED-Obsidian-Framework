---
tags:
  - Character/NPC
  - Generic
charRole:
locatedIn: 
associatedGroup: 
image: z_Assets/icons/Person.svg
imageToken: z_Assets/icons/Person.svg
Source:
---


# `=this.file.name`

## Statblock
%% 
Mook Statsline: [Combat Number, Initiative, COOL, MOVE]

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
note: 

associatedGroup: 
locatedIn:
imageToken:
charRole:

name: Name
MookStatsLine: [Combat Number, Initiative, COOL, MOVE]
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
- name: Important Skill Bases
  desc: (list of skills)
gear: 
- name: Cyberware
  desc: (list cyberware)
cyberware:
- name: Gear
  desc: (list gear)
notes: 
```
<div style="clear: both;"></div>

## Summary
{{description}}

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

