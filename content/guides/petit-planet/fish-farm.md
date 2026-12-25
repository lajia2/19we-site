---
title: "Petit Planet Fish Farm Layout: Boost Radiant Spawns"
description: "Petit Planet fish farm layout: exact 6x6 pond shapes, height layers, 13-tile spacing and waterfall rules to stack freshwater spawns and roll radiant fish faster."
date: 2026-12-25
draft: false
games: ["Petit Planet"]
game: "Petit Planet"
genre: "Cozy Life Simulation"
categories: ["Guides"]
author: "19WE"
lastVerified: 2026-12-25
lastmod: 2026-12-25
platform: "PC / iOS / Android"
version: "v1.0 Season of Snowfall"
tags: ["Fishing", "Terraforming"]
cover: /images/screenshots/petit-planet/3.webp
coverAlt: "Petit Planet official screenshot of a decorated planet home with the build toolbar visible"
imageCredit: "Screenshot via App Store (HoYoverse)"
---

**A Petit Planet fish farm is a set of built ponds that replaces the planet's natural rivers and lakes, so every freshwater spawn lands where you can reach it in one walking loop.** Player testing has pinned down the shape and distance rules behind reliable spawns; because a radiant fish can only appear in place of a fresh spawn, a compact farm is also the fastest way to roll one.

{{< figure src="/images/screenshots/petit-planet/3.webp" alt="Petit Planet official screenshot of a decorated planet home with the build toolbar visible" caption="Water Mode and Cliff Mode are part of Planetmaker, the same build toolset used for terrain and housing." >}}

## Unlock the tools and clear the old water

Terraforming unlocks at **Luca Arbor Lv. 23**, after the `Let's Go Watch the Meteor Shower` task, and brings both **Water Mode** and **Cliff Mode** (Output Lag, checked 25 December 2026). Open Planetmaker with **K** on PC, or from the mobile menu; **Ctrl+Z** undoes a step on PC. Digging and filling water costs no materials, only time.

**Delete every natural river and lake first.** Fish only refill in water that has been fished out, and if the starting river or a decorative pond is still on the map, fresh spawns go there instead of into your farm. Filling natural rivers does not affect the ocean or Coastal Waters, so sea fishing keeps working as usual.

## The shape and distance rules

Two player tests — Output Lag's fish-farm guide and Petit Planet Wiki's pond-build guide (updated 23 December 2026) — agree on the core triggers, with a few differences noted below:

| Rule | What to build | Why |
|---|---|---|
| Minimum pool | **3×3** or a channel at least **3 tiles wide** | Anything smaller spawns nothing; 3×3+ reads as **River** habitat |
| Lake pool | An **exact 6×6 square** | In wiki testing, removing one tile, splitting into two 3×6 pools, or using an irregular 36-tile shape produced zero lake fish over nearly an hour or two |
| Height | Lowland on the town level or one layer up; Mountain two Cliff Mode layers above town | Height decides whether lowland or highland lake species bite |
| Waterfall | **One waterfall tile** on the pond's outer edge, with water falling into the lower pool | Adds **Waterfall Downstream** species; water at the top of the fall does not count |
| Spawn distance | Walk roughly **12–15 tiles away** from a pond before expecting it to restock | Fish do not spawn right beside the player; a 6×6 shows about three fish at once, a 3×3 at most one |

**The two sources disagree on exact numbers.** Output Lag describes a 13-tile refill distance and treats town ground as layer 1, with Lowland Lake on layers 1–2 and Mountain Lake on layer 3+. Petit Planet Wiki counts the beach as layer 1 and Friendship Center height as layer 2 (Lowland), with one layer higher giving Mountain Lake, and reports a 15-tile spawn radius from an AFK test. Both land in the same practical range: build a 6×6 at two different heights, then verify by catch. **Rainbow Trout or Obscure Pufferfish** confirms Mountain Lake; **Kaluga** (Hexia) confirms Lowland Lake; **Redmoon Snakehead** confirms Waterfall Downstream.

The wiki also reports a cap of **exactly four bodies of water** per planet and 13 tiles of land between separate ponds, while Output Lag's terraced and ring layouts pack more connected 6×6 sections with 1-tile grass walls. Treat the four-body cap as a warning to sketch your layout before digging, and check spawn behaviour on your own planet rather than assuming either build transfers exactly.

{{< figure src="/images/screenshots/petit-planet/7.webp" alt="Petit Planet official winter screenshot showing a snowy hot spring pool with Neighbors" caption="Winter-only fish are worth targeting first: once the season turns, they leave the pond list." >}}

## Three layouts to copy

1. **Starter terraced farm (about 20 tiles across, near town).** Clear the area's trees and bushes into storage, then fill all natural water. Dig a 3-wide river along one edge at town height. Raise one Cliff Mode band and dig two 6×6 ponds with a one-tile grass wall between them. Raise two more layers behind and dig two more 6×6 ponds, then cut a single waterfall tile from the high ponds down into the lower ones. Add a ramp — slopes need three free tiles in front of the cliff — leave Planetmaker and walk away.
2. **Four spaced 13×13 ponds (wiki's tested build).** Set aside a 13×13 square of water and read it as four 6×6 fishing sections. Leave 13 tiles of land, then place the next pond; split two ponds on the plains and two raised two layers, ring them with third-layer terrain so water spills as falls. This spreads the fishery across the planet but covers every freshwater habitat twice.
3. **Infinite loop ring (Reddit / wiki summary).** Pack 6×6 sections into a square ring with 1-tile grass walls, half on level 2 and half on level 3, each fed by a waterfall, and leave the middle (about 15×15) empty. **Walk the outside loop in one direction and never stand in the center** — the ring supplies the 12–15 tiles of distance on the far side while you fish the near side. A shared planet code, `USA-IXRECIT8`, carries a build made along these lines.

Whichever you choose, if a pond keeps fishing empty, check for leftover natural water elsewhere on the planet before rebuilding the pond itself.

## Why this helps radiant fish and winter catches

Radiants only replace a **fresh spawn**, so the value of a farm is spawn volume per hour, not a hidden luck bonus. A single player report puts a tall pond stack at roughly **68 freshwater fish in 15 minutes, about 20 of them purple**; treat that as one player's result, not a guaranteed rate. Once a radiant appears, swap it into the Omni-Gallery before selling — see [Petit Planet Radiant Fish](/guides/petit-planet/radiant-fish/) and the [museum guide](/guides/petit-planet/museum/).

In **Season of Snowfall**, 12 fish are winter-only. Goldfish, Zebrafish, Alligator Gar, Obscure Pufferfish, Rainbow Shiner and Cherry Salmon appear in farm ponds only during winter, while Pond Smelt and Chum Salmon also need snow. Weather starts at Luca Arbor Lv. 5, so check the Weather Clock and fish during snow. Some encyclopedia entries list **Rainy** weather, which winter never has — those species wait until rain returns around early spring. The 48 event-only creatures are caught on seasonal islets in Hexia Zone H84, not in home ponds.

## Quick answers

- **Do I need to farm to catch fish?** No. Rivers, plain lakes, waterfall pools and mountain lakes all work naturally; the farm removes travel time. See [Petit Planet Fishing](/guides/petit-planet/fishing/) for rod and reeling basics.
- **Why are all my catches river fish?** Any pool 3×3 or larger counts as River habitat, and river fish are the most common species in every freshwater type. Use an exact 6×6 for lake fish and a waterfall edge for downstream fish.
- **Where does Terraforming unlock?** Luca Arbor Lv. 23, via `Let's Go Watch the Meteor Shower`. See [Terraforming](/guides/petit-planet/terraforming/) and the [Luca Arbor guide](/guides/petit-planet/luca-arbor/).

## Source note

Pond dimensions, height layers, waterfall triggers, spacing, spawn-radius tests, winter species and the `USA-IXRECIT8` planet code come from player guides **Output Lag** ("Petit Planet Fish Farm") and **Petit Planet Wiki** ("Petit Planet Fish Farm – Pond Sizes and Spawns", updated 23 December 2026), both checked 25 December 2026, plus a Reddit loop layout summarised by the wiki. HoYoverse publishes no official pond-shape or spawn-radius rules; where the two guides disagree on layers, water-body cap or distance, both figures are shown above and the in-game catch result is the authority.

## More guides

- [Petit Planet Radiant Fish: How to Catch Shiny Variants](/guides/petit-planet/radiant-fish/)
- [Petit Planet Fishing Guide: Water Types, Rod & Line Fixes](/guides/petit-planet/fishing/)
- [Petit Planet Terraforming: Water Mode & Cliff Mode](/guides/petit-planet/terraforming/)
- [Petit Planet Guides Hub](/games/petit-planet/)
