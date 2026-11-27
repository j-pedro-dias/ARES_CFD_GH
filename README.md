# ARES_CFD_GH
ARES_CFD — Beta 0.1.0
Release type: Closed beta
Target environment: Rhino 8 / Grasshopper

ARES_CFD is a research-oriented Grasshopper plugin developed to support computational fluid dynamics workflows, with particular application to artificial reef design and hydrodynamic analysis.
This beta release is intended to evaluate the plugin's functionality, usability, stability and compatibility across different user environments.

This is an experimental release. Some components and workflows may still be under development. Results should be independently checked before being used for research conclusions or engineering decisions.


Please report bugs, usability issues and suggestions through the designated feedback channel.
Thank you for contributing to the development of ARES_CFD.

Required · before using the simulation workflow
Install OpenFOAM
Install an OpenFOAM distribution before using ARES CFD’s simulation workflow, and make it reachable through WSL. The plugin includes an installation detector and runner, but it does not install OpenFOAM for you. Check that your chosen distribution launches successfully in WSL before running a case.

Recommended · optional companion
Install ParaView
ParaView is a useful companion for interactive 3D inspection of OpenFOAM meshes and fields. It is separate from ARES CFD and is not required to configure or run a case with the plugin.

ARES-CFD includes a dedicated wake-analysis and post-processing system that connects OpenFOAM CFD simulation results with the Grasshopper visual programming environment. The CFD Results component's numerical outputs should be connected to it to process the velocity feld and mesh information, calculate hydrodynamic wake characteristics, and make the resulting numerical and spatial information available inside Grasshopper. This creates a workfow in which the user can move from a reef geometry and a CFD simulation to quantitative wake measurements and their corresponding three-dimensional representation, without manually exporting results to separate post-processing software.
