+++
title = "Into the Inferno [DPS]"
description = "Press Everything Off Cooldown in Fire Attunement"
date = 2025-07-02
updated = 2026-12-03
draft = false
template = "build.html"

[taxonomies]
categories = ["group"]
tags = ["power","condi","hybrid","elementalist","tempest","hot","lowcog","lowrep"]
authors = ["scooby"]
specs = ["tempest","elementalist"]

[extra]
series = "elementalist"
tagline = "I am become Fire, destroyer of raids."
keywords = "Guild Wars 2, GW2, LI, Elementalist, Tempest"
toc = true
balance = "2026-07"
benchmark = "38.3k DPS (roughly)"
apm = "50"
log = "https://dps.report/hmBp-20260716-230307_golem"
+++

## Notes

---

Press everything off cooldown while in {{ skill(id="5492") }}.

With the addition of Major Grandmaster trait {{ trait(id="1675" , name="Inferno") }}, burning you do now scales off of your Power instead of Condition Damage. This build attempts to maximise this trait by staying in {{ skill(id="5492") }} as much as possible.

This build does ~55% of your total damage in Burning, with the remaining ~45% in Power, easily making it a Hybrid DPS build.

## Gearing

{{ light(stat="Berserker's", rune="Flame Legion") }}
{{ scepter_main(stat="Berserker's", sigil="Smoldering") }}
{{ focus_off(stat="Berserker's", sigil="Bursting") }}
{{ trinkets(
	back="Berserker's",
	accessory1="Berserker's",
	accessory2="Berserker's",
	ring1="Berserker's",
	ring2="Berserker's",
	amulet="Berserker's",
	relic="Last Tyrant") }}

- Food: {{ item(id="91709", name="Plate of Coq Au Vin with Salsa") }} or {{ item(id="12467", name="Plate of Truffle Steak") }}
- Enhancement: {{ item(id="78305", name="Superior Sharpening Stone") }}

## Build

{{ chatlink(code="[&DQYfPSkfMBfHEnQAwxLLAMsAcwC+AVABJgAAAAAAAAAAAAAAAAAAAAAAAAADVgAxAGcAAA==]") }}


## Rotation

---

Your rotation consists of a simple opener and a {{ skill(id="5492") }} priority.

**Opener:**
> 1. Always be in {{ skill(id="5492") }}
> 1. {{ skill(id="5692") }} (Scepter Fire 2)
> 1. {{ skill(id="5736") }}
> 1. {{ skill(id="5497") }} (Focus Fire 4)
> 1. {{ skill(id="5675") }} (Scepter Fire 3)
> 1. {{ skill(id="5678") }} (Focus Fire 5)
> 1. {{ skill(id="29706") }}

**{{ skill(id="5492") }} Priority:**
> 1. {{ skill(id="29706") }}
> 1. {{ skill(id="5675") }} (Scepter Fire 3)
> 1. {{ skill(id="5497") }} (Focus Fire 4)
> 1. {{ skill(id="5692") }} (Scepter Fire 2)
> 1. {{ skill(id="5736") }} ({{ skill(id="5734") }} in {{ skill(id="5492") }})
> 1. {{ skill(id="5542") }}
> 1. {{ skill(id="5678") }} (Focus Fire 5)
> 1. {{ skill(id="5666") }}

You should also:

**Cast Off Cooldown:**
> 1. {{ skill(id="30662") }}
> 1. {{ skill(id="25499") }}

All of these skills have no cast time and can be cast anytime, even during {{ skill(id="29706") }}.

## Crowd Control

---

Your CC skills are:

**CC Skills:**
> 1. {{ skill(id="5538") }} (Scepter Water 2)
> 2. {{ skill(id="5556") }} (Focus Water 4)
> 3. {{ skill(id="5490") }} (Focus Water 5)
> 4. {{ skill(id="5694") }} (Scepter Air 3)
> 5. {{ skill(id="5562") }} (Focus Air 5)
> 6. {{ skill(id="5696") }} (Scepter Earth 3)
> 7. {{ skill(id="5555") }} (Focus Earth 4)

To CC, perform the following:

**Simplified CC Rotation:**
> 1. {{ skill(id="5493") }} 2 4 5
> 2. {{ skill(id="5494") }} 3 5
> 3. {{ skill(id="5495") }} 3 4

Then return to {{ skill(id="5492") }} as soon as you are able to.

## Video

---

{{ youtube(id="gibWzM2xtWo") }}

## Recent Patch Changes

 - Tempestuous Aria: Increased the condition damage bonus from 5% to 7% in PvE only.
 - Transcendent Tempest: Increased the condition damage bonus from 20% to 25% in PvE only.
 - Last Tyrant has been added to the build. 

This build no longer relies heavily on landing {{ skill(id="5497") }} (Focus Fire 4) to maintain {{ item(id="100947", name="Relic of Fireworks") }} uptime. This provides higher flexibility and firepower. 