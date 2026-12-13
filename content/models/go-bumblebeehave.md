---
title: go-Bumble-BEEHAVE
summary: The bumblebee model Bumble-BEEHAVE in Go, faithful to the NetLogo code.
weight: 20
original: Bumble-BEEHAVE, in the version that ships with BEE-STEWARD
species: Six bumblebee species (*Bombus*) and the cuckoo bumblebee *Psithyrus*
developer: Peter Pothmann
repository: https://github.com/peterpothmann/go-bumblebeehave
tools:
  - name: go-Bumble-BEEHAVE-ui
    url: https://github.com/peterpothmann/go-bumblebeehave-ui
    description: Graphical user interface (in development)
references:
  - text: "Becher MA, Twiston-Davies G, Penny TD, Goulson D, Rotheray EL, Osborne JL (2018) Bumble-BEEHAVE: a systems model for exploring multifactorial causes of bumblebee decline at individual, colony, population and community level. *Journal of Applied Ecology* 55: 2790–2801."
    doi: 10.1111/1365-2664.13165
  - text: "Becher MA, Grimm V, Knapp J, Horn J, Twiston-Davies G, Osborne JL (2016) BEESCOUT: A model of bee scouting behaviour and a software tool for characterizing nectar/pollen landscapes for BEEHAVE. *Ecological Modelling* 340: 126–133."
    doi: 10.1016/j.ecolmodel.2016.09.013
  - text: "Twiston-Davies G, Becher MA, Osborne JL (2021) BEE-STEWARD: A research and decision-support software for effective land management to promote bumblebee populations. *Methods in Ecology and Evolution* 12: 1809–1815."
    doi: 10.1111/2041-210X.13673
---

go-Bumble-BEEHAVE translates the bumblebee model Bumble-BEEHAVE from NetLogo to Go, in the version that ships with BEE-STEWARD. BEE-STEWARD simulates bumblebee colonies over several years in a nectar and pollen landscape built from maps.

## Scope

go-Bumble-BEEHAVE translates the complete model. It keeps the names, the structure and the quirks of the NetLogo code, so every result can be traced back to the NetLogo code.

## Validation

Over 100 runs, the results of go-Bumble-BEEHAVE agree with those of NetLogo ([validation report](https://github.com/peterpothmann/go-bumblebeehave/blob/main/go/validation/validation-report.md)).

## Usage

go-Bumble-BEEHAVE is a command line program. It reads the NetLogo input files unchanged.
