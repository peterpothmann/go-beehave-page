---
title: BEEHAVE models in Go
lead: Models of the BEEHAVE family, translated from NetLogo to the programming language Go.
---

## The BEEHAVE family

[BEEHAVE](https://beehave-model.net/) is a family of models that simulate bee colonies and their foraging in a landscape. The models are written in [NetLogo](https://ccl.northwestern.edu/netlogo/):

- **BEEHAVE** simulates a honeybee colony ([Becher et al. 2014](https://doi.org/10.1111/1365-2664.12222)).
- **BEEHAVEecotox** adds the exposure to pesticides and their effects on the bees to BEEHAVE ([Preuss et al. 2022](https://doi.org/10.1002/etc.5467)).
- **BEESCOUT** builds nectar and pollen landscapes from maps ([Becher et al. 2016](https://doi.org/10.1016/j.ecolmodel.2016.09.013)).
- **Bumble-BEEHAVE** simulates bumblebee colonies and populations ([Becher et al. 2018](https://doi.org/10.1111/1365-2664.13165)).
- **BEE-STEWARD** combines Bumble-BEEHAVE and BEESCOUT into a decision support tool for land management ([Twiston-Davies et al. 2021](https://doi.org/10.1111/2041-210X.13673)).

## Why Go

The Go versions run faster than NetLogo and do not need a graphical interface. They therefore suit large experiments on a computing cluster, and other Go programs can use them as a library. All Go versions on this site are built on the [Ark](https://github.com/mlange-42/ark) entity component system.
