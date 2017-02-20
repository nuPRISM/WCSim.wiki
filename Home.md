Welcome to the NuPRISM WCSim wiki!

# Introduction

# Workflow
NuPRISM/master: official release branch for NuPRISM used for MC generation. Based on frozen versions of NuPRISM/develop at some points. Tagged?

The original workflow was supposed to be that NuPRISM development branched off NuPRISM/develop, and was then pulled into NuPRISM/master whenever we freeze. WCSim development should branch off WCSim/develop and then pull into WCSim/master. When there is a WCSim freeze the new WCSim code is incorporated into NuPRISM/develop, then into NuPRISM/master for the next freeze.

# GitHub info

A good starting point is the [WCSim Wiki](https://github.com/WCSim/WCSim/wiki)

# NuPRISM WCSim specific features, not in standard WCSim

* NEUT ROOTracker support for neutrino simulations
* NuPRISM geometry
* 3" and 5" PMTs (only geometry)
