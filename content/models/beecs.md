---
title: beecs
summary: The honeybee model BEEHAVE in Go.
weight: 10
original: BEEHAVE
species: Honeybee (*Apis mellifera*)
developer: Martin Lange
repository: https://github.com/mlange-42/beecs
tools:
  - name: beecs-cli
    url: https://github.com/mlange-42/beecs-cli
    description: Command line app with basic plots
  - name: beecs-ui
    url: https://github.com/mlange-42/beecs-ui
    description: Graphical user interface, in a window or in a web browser
references:
  - text: "Becher MA, Grimm V, Thorbek P, Horn J, Kennedy PJ, Osborne JL (2014) BEEHAVE: a systems model of honeybee colony dynamics and foraging to explore multifactorial causes of colony failure. *Journal of Applied Ecology* 51: 470–482."
    doi: 10.1111/1365-2664.12222
---

beecs translates the honeybee model BEEHAVE from NetLogo to Go. BEEHAVE simulates the development of a honeybee colony and its foraging for nectar and pollen in a landscape.

## Scope

beecs implements the colony model and the foraging model of BEEHAVE.

## Validation

The colony dynamics of beecs agree with those of BEEHAVE ([tests](https://github.com/mlange-42/beecs/tree/main/_tests)).

## Usage

beecs is a Go library. A command line app and a graphical user interface build on it.
