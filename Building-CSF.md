# _Taranos:CSF_ - Building the Framework

Currently [January 2017], _Taranos:CSF_ consists of 2 buildable components:

- *Taranos Core* is the domain modeling and services embeddable core.  Instructions for building it can be found in its project [here](https://github.com/taranos/taranoscsf-core).

- *Taranos Reference Server* is a RESTful web API service wrapper for the core.  Instructions for building it, including integrating the core, can be found in its project [here](https://github.com/taranos/taranoscsf-refserver).

There are additional project artifacts that do not require building per se.  They are:

- A Python package named ``taranoscsfpapi`` containing a high-level *Pseudo-API*.  In can be found in its project [here](https://github.com/taranos/taranoscsf-papi).

- A Swagger definition for the Taranos web APIs can be found in its project [here](https://github.com/taranos/taranoscsf-api).