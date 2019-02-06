# Welcome to the FEOTS wiki!
The Fast Equilibration of Ocean Tracers Software (FEOTS) is a post-processing tool developed for conducting offline tracer simulations with [POP](http://www.cesm.ucar.edu/models/ccsm4.0/pop/doc/users/POPusers_main.html) output.

FEOTS was inspired by the original work of [Ann Bardin, Francois Primeau, and Keith Lindsay in 2014](https://escholarship.org/content/qt7rb5h01x/qt7rb5h01x.pdf). FEOTS was designed to begin tackling eddy-resolving scales and offline tracer simulations for global and regional scenarios.

## What FEOTS does
FEOTS enables scientists to leverage fluid transport operators from state-of-the-art climate simulations to conduct their own studies using passive tracers. Applications include ocean modeling of radionuclides, ocean-biogeochemical phenomena, and water mass tagging and mixing.

### Diagnoses fluid transport operators
FEOTS contains utilities for making Impulse Fields (IFs), based on solutions to a graph coloring problem. 

The Impulse Fields are ingested into POP to generate Impulse Response Fields (IRFs). These IRFs encode the effect of advection and diffusion as implemented by POP.

From the IRFs and the IFs, we can generate sparse matrices, Transport Operators, that represent the stencil operations of POP's dynamical core for advection and diffusion. 


### Conducts offline tracer simulations
With the Transport Operators, we can simulate passive tracer systems. The transport operators give us the ability to advect and diffuse tracers with flow fields diagnosed from state-of-the-art configured ocean general circulation models. By supplying source and sink terms in addition to the transport operators, scientists can study fluid tracer systems offline at a fraction of the compute costs.

## Getting Started

