---
title: beecs-ecotox
summary: The pesticide model BEEHAVEecotox in Go, built on beecs.
weight: 15
original: BEEHAVEecotox
species: Honeybee (*Apis mellifera*)
developer: Felix Zeitner
repository: https://github.com/fzeitner/beecs-ecotox
tools: []
references:
  - text: "Preuss TG, Agatz A, Goussen B, Roeben V, Rumkee J, Zakharova L, Thorbek P (2022) The BEEHAVEecotox model: integrating a mechanistic effect module into the honeybee colony model. *Environmental Toxicology and Chemistry* 41: 2870–2882."
    doi: 10.1002/etc.5467
  - text: "Becher MA, Grimm V, Thorbek P, Horn J, Kennedy PJ, Osborne JL (2014) BEEHAVE: a systems model of honeybee colony dynamics and foraging to explore multifactorial causes of colony failure. *Journal of Applied Ecology* 51: 470–482."
    doi: 10.1111/1365-2664.12222
---

beecs-ecotox translates the honeybee model BEEHAVEecotox from NetLogo to Go. BEEHAVEecotox extends BEEHAVE by the exposure of the bees to pesticides and the effects of the pesticides on the colony.

## Scope

beecs-ecotox adds the core of BEEHAVEecotox to [beecs](../beecs/). Several pesticide applications in one run are not yet included.

## Validation

The colony dynamics, the exposure and the dose-response of beecs-ecotox agree with those of BEEHAVEecotox ([tests](https://github.com/fzeitner/beecs-ecotox/tree/main/_tests)).

## Usage

beecs-ecotox runs from a copy of its repository.
