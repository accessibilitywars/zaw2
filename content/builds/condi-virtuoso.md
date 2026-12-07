+++
title = "Bleedstorm [cDPS]"
description = "Duelist condi Virtuoso build with no weapon swaps."
date = 2026-12-08
draft = false
template = "build.html"

[taxonomies]
categories = ["group"]
tags = ["dagger","pistol","condi","mesmer","virtuoso","hot","eod","lowcog","lowrep"]
authors = ["xellink"]
specs = ["virtuoso", "mesmer"]

[extra]
series = "mesmer"
tagline = "Sharp bleeds, sharp mind."
keywords = "Guild Wars 2, GW2, LI, Virtuoso"
toc = true
balance = "2026-11"
benchmark = "35.2k DPS"
apm = "46"
log = "https://dps.report/eaJ1-20261208-012223_golem"
+++

A primarily bleed based build that applies bleed through critical hits.

## Notes

---

Condition Virtuoso is a build that is simple to play with consistent damage and ranged uptime. That allows you to freely position yourself and maintain your damage output, even when mechanics force you into range. This build also has decent CCs, and has multiple skills that can be swapped around for more utility, making it an excellent beginner's build for many situations.

## Gearing

{{ light(
	head="Sinister",
	shoulders="Rampager's",
	chest="Sinister",
	arms="Rampager's",
	legs="Sinister",
	feet="Rampager's",
	rune="Krait") }}
{{ dagger_main(stat="Sinister", sigil="Bursting") }}
{{ pistol_off(stat="Rampager's", sigil="Earth") }}
{{ trinkets(
	back="Sinister",
	accessory1="Rampager's",
	accessory2="Sinister",
	ring1="Sinister",
	ring2="Rampager's",
	amulet="Sinister",
	relic="Aristocracy") }}

- Food: {{ item(id="91804", name="Spherified Cilantro Oyster Soup") }}
- Enhancement: {{ item(id="48917", name="Toxic Tuning Crystal") }}

<small> *There are multiple gear combinations that will arrive at the same total value of stats.* </small>
<small> *Make sure you are at crit cap (60%) and condition cap (15%).* </small>

## Build

{{ chatlink(code="[&DQcYPQEVQjsjDw8BjwGGAYMBgQGBAWsB5Rq8AQAAAAAAAAAAAAAAAAAAAAADLwA2AFoAAA==]") }}

## Rotation

---

You should space out your Bladesong Skills in order to upkeep {{ trait(id="2204") }}, as this provides you with a +5% all damage buff. However, as you only want to use Bladesong Skills when you have 5 stacks of Blades, this naturally spaces out your Bladesong Skills, allowing you to maintain full uptime of {{ trait(id="2204") }}.

#### Opener

> 1. {{ skill(name="Bladesong Sorrow") }}
> 1. Phantasms
>     * {{ skill(id="10175") }} (Pistol 4)
>     * {{ skill(id="10267") }}
> 1. {{ skill(id="21750") }} (Heal resets Phantasms)
> 1. Phantasms
>     * {{ skill(id="10175") }} (Pistol 4)
>     * {{ skill(id="10267") }}

#### DPS Rotation

Use all your damage skills off-cooldown:

> 1. {{ skill(id="24755") }}
> 1. Blade skills *(only use with 5 blades)*
>     * {{ skill(name="Bladeturn Requiem") }}
>     * {{ skill(name="Bladesong Sorrow") }}
>     * {{ skill(id="62617") }}
> 1. Phantasms -> Reset when available
>     * {{ skill(id="10175") }} (Pistol 4)
>     * {{ skill(id="10267") }}
> 1. Weapon Skills 1-4

* <small>Do not delay {{ skill(id="24755") }}. It has no cast time and will not interrupt your current action.</small>

#### Crowd Control 

> 1. {{ skill(id="10229") }} (Pistol 5) 
> 2. {{ skill(id="62602") }} (F3)
> 3. {{ skill(id="10232") }}

Bring another weapon if you need more CC

If even more CC is required, replace {{ skill(id="24755") }} with {{ skill(name="Signet of Humility") }}. {{ skill(name="Signet of Humility") }} is one of the largest CC skills in the game, doing 600 breakbar damage, and should be prioritised above all other CC skills if you have brought it.

## Sustainability

{{ skill(name="Bladesong Distortion") }} is also a very long immune skill, up to 3.75 seconds if you use it with maximum stacks of blades, and should be your panic button. It can also be used to skip mechanics on various encounters. 

## Reflects 

If you need reflects, replace {{ skill(id="10267") }} with {{ skill(id="10302") }}.

## Benchmark

This benchmark is not grinded for and done without full infusions. You should be able to surpass 36k with optimisations. 