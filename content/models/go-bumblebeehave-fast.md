---
title: go-Bumble-BEEHAVE-fast
summary: The bumblebee model Bumble-BEEHAVE in Go, optimised for speed.
weight: 30
original: Bumble-BEEHAVE, in the version that ships with BEE-STEWARD
species: Six bumblebee species (*Bombus*) and the cuckoo bumblebee *Psithyrus*
developer: Peter Pothmann
repository: https://github.com/peterpothmann/go-bumblebeehave-fast
tools: []
references:
  - text: "Becher MA, Twiston-Davies G, Penny TD, Goulson D, Rotheray EL, Osborne JL (2018) Bumble-BEEHAVE: a systems model for exploring multifactorial causes of bumblebee decline at individual, colony, population and community level. *Journal of Applied Ecology* 55: 2790–2801."
    doi: 10.1111/1365-2664.13165
  - text: "Becher MA, Grimm V, Knapp J, Horn J, Twiston-Davies G, Osborne JL (2016) BEESCOUT: A model of bee scouting behaviour and a software tool for characterizing nectar/pollen landscapes for BEEHAVE. *Ecological Modelling* 340: 126–133."
    doi: 10.1016/j.ecolmodel.2016.09.013
  - text: "Twiston-Davies G, Becher MA, Osborne JL (2021) BEE-STEWARD: A research and decision-support software for effective land management to promote bumblebee populations. *Methods in Ecology and Evolution* 12: 1809–1815."
    doi: 10.1111/2041-210X.13673
---

go-Bumble-BEEHAVE-fast translates the bumblebee model Bumble-BEEHAVE from NetLogo to Go, in the version that ships with BEE-STEWARD. BEE-STEWARD simulates bumblebee colonies over several years in a nectar and pollen landscape built from maps.

## Scope

go-Bumble-BEEHAVE-fast translates the complete model. It started as a copy of [go-Bumble-BEEHAVE](../go-bumblebeehave/), with simplified code and cleaned-up names. One run takes about 200 times less time than in NetLogo.

## Validation

Over 100 runs, the results of go-Bumble-BEEHAVE-fast agree with those of NetLogo ([list of differences to NetLogo](https://github.com/peterpothmann/go-bumblebeehave-fast/blob/main/docs/changes.md)).

## Usage

go-Bumble-BEEHAVE-fast is a command line program. A run file holds all inputs and can define experiments over many parameter values and landscapes.
