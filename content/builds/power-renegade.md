+++
title = "Lord of the Burst [pDPS]"
description = "This build performs better in actual fights due to its bursty nature."
date = 2026-12-03
draft = false
template = "build.html"

[taxonomies]
categories = ["group"]
tags = ["greatsword", "sword","power","revenant","renegade","pof","lowcog","lowphys","lowrep"]
authors = ["shinokage"]
specs = ["renegade", "revenant"]

[extra]
series = "revenant"
tagline = "This build performs better in actual fights due to its bursty nature."
keywords = "Guild Wars 2, GW2, LI, Renegade"
toc = true
balance = "2026-11"
benchmark = "35.5k DPS"
apm = "43"
log= "https://dps.report/9d6x-20261129-141524_golem"
+++

## Gearing

{{ heavy(
	head="Dragon's",
	shoulders="Dragon's",
	chest="Dragon's",
	arms="Dragon's",
	legs="Dragon's",
	feet="Dragon's",
	rune="Dragonhunter") }}
{{ sword_main(stat="Berserker's", sigil="Force") }}
{{ sword_off(stat="Berserker's", sigil="Air") }}
{{ greatsword(stat="Berserker's", sigils=["Force", "Hydromancy"]) }}
{{ trinkets(
	back="Berserker's",
	accessory1="Berserker's",
	accessory2="Berserker's",
	ring1="Berserker's",
	ring2="Dragon's",
	amulet="Dragon's",
	relic="Shackles") }}

> Alternatives: Full Berserker's and/or Scholar runes

#### Consumables

- {{ item(id="91805", name="Cilantro Lime Sous-Vide Steak") }}
- {{ item(id="78305", name="Superior Sharpening Stone") }}

## Build

{{ chatlink(code="[&DQkDJg8qPyrcEdwR1BErEisSBhIGEtQRyhHKEQUCAgDUESsSBhIAAAAAAAACMgBaAAA=]") }}

## Rotation

#### Precast/Opener
* Start in Kalla/GS
* Precast (Heal)
* Opener
    1. {{ skill(id="41220") }}
    2. {{ skill(id="40485") }}
    3. {{ skill(id="62929") }}
    4. {{ skill(id="28134") }} (Sword/Sword)

#### DPS Rotation 
* {{ skill(id="28134") }} (Sword/Sword)
    1. {{ skill(id="29233") }} (Sword 2) -> {{ skill(id="27107") }}
    2. {{ skill(id="27074") }} (Sword 5)
    3. {{ skill(id="28472") }} (Sword 4)
    4. Burn excess energy/Autos till Kalla is available
* {{ skill(id="41858") }} (Greatsword)
    1. {{ skill(id="41220") }}
    2. {{ skill(id="40485") }}
    3. {{ skill(id="62929") }} (G.Sw 5)
    4. Burn excess energy/Autos till Shiro is available
* Repeat

> Notes: 
> * <small>The Kalla Phase is similar to the opener.</small>
> * <small>Use {{ skill(id="42836") }}, {{ skill(id="29233") }} {{ skill(id="40485") }} and {{ skill(id="41220") }} to burn off extra energy.</small>
> * <small>Casting {{ skill(id="27107") }} right after {{ skill(id="29233") }} allows you to cast it twice before swapping legends, thus increasing DPS slightly.</small>
> * <small>This will put you under 10 energy consistently but may take some practice.</small>
> * <small>Avoid Dodging, as it removes **Critical Chance** from {{ trait(id="2142") }}.</small>

## Crowd Control

1. {{ skill(id="28406") }} (in {{ skill(id="28134") }})  
2. {{ skill(id="41220") }} (in {{ skill(id="41858") }})
