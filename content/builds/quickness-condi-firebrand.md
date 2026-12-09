+++
title = "Quickbrand [qDPS]"
description = "Simple Axe/Torch Firebrand with no weapon swap."
date = 2026-12-09
draft = false
template = "build.html"

[taxonomies]
categories = ["group","solo"]
tags = ["axe","torch","condi","quickness","guardian","firebrand","pof","lowcog"]
authors = ["xellink"]
specs = ["firebrand", "guardian"]

[extra]
series = "guardian"
tagline = "Can you quick DPS? I can DPS quickly."
keywords = "Guild Wars 2, GW2, LI, Firebrand, quickness"
toc = true
balance = "2026-11"
benchmark = "26.3k DPS solo"
benchmark2 = "29k DPS allies"
apm = "59"
log = "https://dps.report/4DtC-20261209-000033_golem"
+++

## Notes

---

The classic Quickbrand is a condition build that has been adapted to function without weapon swapping. This build is very easy to remember, and the skills are positioned in a way they don't interrupt each other.

The downside of this build is the relatively high APM and repetitive button presses. 

## Gearing

---

{{ heavy(stat="Viper's", rune="Trapper") }}
{{ axe_main(stat="Viper's", sigil="Bursting") }}
{{ torch_off(stat="Viper's", sigil="Smoldering") }}
    {{ trinkets(
    back="Viper's",
    accessory1="Viper's",
    accessory2="Viper's",
    ring1="Viper's",
    ring2="Viper's",
    amulet="Viper's",
    relic="Last Tyrant") }}

- Food: {{ item(id="91878", name="Cilantro and Cured Meat Flatbread") }} OR {{ item(name="Plate of Beef Rendang") }}
- Enhancement: {{ item(name="Magnanimous Tuning Crystal") }} 

## Build

---

{{ chatlink(code="[&DQEQGio+PhlLFzgBehYtARUXuQH+AP4AiRJxEgAAAAAAAAAAAAAAAAAAAAADBQBmADYAAA==]") }}

## Rotation

---

#### Providing Quickness

---

1. Your tome skills provide quickness every 3 casts due to {{ trait(id="2076") }}. You want to spam your tome skills to overcap quickness.
2. Your elite skill, {{ skill(id="29965") }} provides quickness. 
3. {{ skill(id="40915") }}➜{{ skill(id="42983") }}➜{{ skill(id="41988") }} directly provides quickness. Mantras don't have any cast time. You generally want to cast your mantras as soon as you can simultaneously with your opener as detailed below. 

#### Opener

---

Start with your Weapon Skills from left to right, the order is not particularly important as long as you expend all your skills before using your tome skills 

> 1. {{ skill(id="29965") }} (Elite)
> 1. {{ skill(id="40624") }} (Axe 2)
> 1. {{ skill(id="45402") }} (Axe 3)
> 1. {{ skill(id="9104") }}➜{{ skill(id="9089") }} (Torch 4)
> 1. {{ skill(id="9088") }} (Torch 5)
> 1. Simultaneously cast your mantra skills during the opener
>     * {{ skill(id="42983") }} x 2➜{{ skill(id="41988") }} 
>     * {{ skill(id="45082") }} x 2➜{{ skill(id="42924") }} 

#### DPS Rotation

---

Ensure all charges of {{ skill(id="9089") }} (Torch 4) has been expended before starting the DPS rotation. 

> 1. **{{ skill(id="44364") }}**
>     * **C2: Igniting Burst** (T2)
>     * **C4: Scorched Aftermath** (T4)
>     * **Epi: Ashes of the Just** (T5)
>     * **C1: Searing Spell** (Spam 1 till you are out of pages)
> 1. **Repeat your opener:**
>     * {{ skill(id="29965") }} (Elite)
>     * {{ skill(id="40624") }} (Axe 2)
>     * {{ skill(id="9104") }}➜{{ skill(id="9089") }} (Torch 4)
>     * {{ skill(id="45402") }} (Axe 3)
>     * {{ skill(id="9088") }} (Torch 5)
>     * Simultaneously cast your mantra skills during the opener
> 1. Use Autos until Dormant Justice➜{{ skill(id="44364") }}
> 1. Ensure all charges of {{ skill(id="9089") }} (Torch 4) has been expended before restarting the DPS rotation. (loop)

* <small>Although you do not need boon duration, there is minimal harm in taking some, especially if you are slow in executing the rotation.</small>
* <small>{{ skill(id="9088") }} (Torch 5) is placed at the end of the rotation to prevent cancellation.</small>
* <small>Replacing the Autos with a Pistol/Pistol rotation may increase your DPS but this is not covered in this guide.</small>

## Crowd Control

---

1. **C3: Heated Rebuke** (T3) 
2. {{ skill(id="45402") }} (Axe 3)

* <small>**C3: Heated Rebuke** is a powerful pull.</small>
* <small>You may bring another weapon if you need more CC.</small>

## Benchmark

The benchmark is performed with ascended gear, without cilantro lifesteal effect and without infusions, leaving room for further optimisations. 

## Latest Patch Changes

The build was nerfed in Dec 2026. Although the guide was written before the balance patch, the equivalent benchmark was reproduced after the balance patch. 