+++
title = "Blast and Quickness [qDPS]"
description = "I don't have friends, I got family."
date = 2026-06-21
updated = 2026-11-29
draft = false
template = "build.html"


[taxonomies]
categories = ["group","solo"]
tags = ["sword","pistol","power","quickness","engineer","scrapper","hot","lowphys","lowrep","lowcog"]
authors = ["xellink"]
specs = ["scrapper", "engineer"]

[extra]
series = "engineer"
tagline = "I don't have friends, I got family."
keywords = "Guild Wars 2, GW2, LI, Scrapper"
toc = true
balance = "2026-11"
benchmark = "25k DPS"
apm = "46"
log = "https://dps.report/c1SM-20260618-171341_golem"
+++


---
## Introduction
---

This is build has no kits and provides reliable DPS and an excessive amount of **quickness** with large amounts of **superspeed**.

## Gearing

{{ medium(stat="Berserker's", rune="Scholar") }}
{{ sword_main(stat="Berserker's", sigil="Force") }}
{{ pistol_off(stat="Berserker's", sigil="Air") }}	
{{ trinkets(
	back="Dragon's",
	accessory1="Dragon's",
	accessory2="Dragon's",
	ring1="Dragon's",
	ring2="Dragon's",
	amulet="Berserker's",
	relic="Claw") }}
{{ trinkets(stat="Dragon's", relic="Claw") }}

## Alt Weapon
{{ rifle(stat="Berserker's", sigils=["Force", "Air"]) }}

## Consumables:
- {{ item(id="91805", name="Cilantro Lime Sous-Vide Steak") }}
- {{ item(id="78305", name="Superior Sharpening Stone") }}

## Build
{{ chatlink(code="[&DQMmHwY3Ky0qD4QAJgEmAa4SAAAnEwAAiQGJAQAAAAAAAAAAAAAAAAAAAAADWgA2AFUAAA==]") }}

---

[GW2Skills Link](https://gw2skills.net/editor/?PegAwqlJ0w2abQsGWalOuLftWA-DSRYBRDXwcQ+lRbJQFFgtfLCQoagXDFmBAVA-e)

---

## Notes

#### Granting Quickness and Superspeed

You give quickness through the trait {{ trait(id="2052") }} by performing blast, leap or whirl combos when a field is active. 
Your field skills are 
> 1. {{ skill(id="31248") }}  
> 1. {{ skill(id="56920") }}
> 1. {{ skill(id="31167") }} (no superspeed)

> * <small>Pop your kit fields when lacking before using combos. 
> * <small>Your field gyros provide superspeed but {{ skill(id="31167") }} does not. If you use {{ skill(id="29665") }} with {{ skill(id="31167") }}, it will increase your superspeed uptime and hence increase your DPS.</small>
> * <small>Essentially if you don't want to memorise rotations, if you sweep from right to left (98754321)</small>
> * <small>If you mashed all your field skills and run out of them, you can create one using {{ skill(id="30800") }}, although this is almost never necessary.</small>
> * <small>Other elite skills can provide additional utility/defiance break if you do not require the {{ skill(id="30800") }}.</small>
> * <small>You can also use {{ skill(id="56920") }} if you have allies that have been downed, and this will summon up to 3 seperate Gyros, which will automatically go revive allies nearby.</small>

#### DPS Rotation
1. Start this after providing quickness
2. {{ skill(id="5831") }}
3. {{ skill(id="44110") }}
4. Auto-attack

## Crowd Control

#### CC skills
1. {{ skill(id="6161") }} (used in DPS rotation)
2. {{ skill(id="21661") }} (AED Toolbelt - backup)
3. {{ skill(id="31167") }} (CC + Lightning Field)
4. {{ skill(id="69565") }} (Lightning Field Leap Combo)
5. {{ skill(id="5868") }}(Optional Elite)

#### Solo Play

This build has lots of sustain, self quickness, might and fury, making it an excellent open world build. Additional sustainability can be added on by changing to a more defensive relic (Mist Stranger/Zakiros).

## Benchmark

The estimated DPS is provided without any infusions. 

## Recent Patch Changes

Rifle has been buffed in the latest patch and has been tested to be of almost equivalent damage while still providing 100% quickness uptime.
