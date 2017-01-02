# _Taranos:CSF_ - Project Status

### Below are the current status of the project components as of [January 2017]:

| Component | Description | Status |
|-----------|-------------|--------|
| [*Taranos Core*](https://github.com/taranos/taranoscsf-core) | JVM-based core microservice package | EXPERIMENTAL |
| [*Taranos Reference Server*](https://github.com/taranos/taranoscsf-refserver) | Minimal JVM-based web API service wrapper for Core | EXPERIMENTAL |
| [*Taranos Pseudo-API*](https://github.com/taranos/taranoscsf-papi) | A Python package with high-level API for demos and tooling | EXPERIMENTAL |
| [*Taranos Swagger Spec*](https://github.com/taranos/taranoscsf-api) | Swagger definition for the Taranos web APIs | TBD (available soon) |
| Taranos Basic Client | Project-standard multi-platform sonification rendering client and GUI | TBD |
| Taranos Interface Bridge | A client bridge to one or more open sound device interfaces such as OSC, MIDI, or other audio synthesis technologies (e.g. SuperCollider) | TBD |

> Note:  The author currently uses a purpose-built sound rendering/GUI client for ongoing R&D. Screenshots of the client may appear in documentation, however it is not currently available for downloading. A standard project-supplied rendering client is planned.

### Where:

| Status | Meaning |
|--------|---------|
| TBD | To be done; Not yet implemented |
| EXPERIMENTAL | Early evolution iterations; usable but expect some design and implementation instability |
| ALPHA | Fundamental features stable, basic integration tests succeed |
| BETA | Advanced features stable, advanced integration tests succeed |
| STABLE | Features, defects and performance stabilized; general availability candidate |

***

If you would like to contribute to the Taranos project, the Basic Client and Interface Bridge would be great places to start.  If you would like to create those kinds of components but outside of the scope of control of this project that's fine too!  The "os" in Taranos stands for "open system".  Please let me know if you are working on such a project so I can link to you and provide you with advanced coordination.

If you would be interested in contributing to the other deliverables please understand that pull requests will not be considered until the project-wide status has evolved from EXPERIMENTAL to ALPHA.  This is so the data models, web APIs and their service implementations can be evolved as consistently as possible in this early phase.  But of course suggestions and comments are welcome.