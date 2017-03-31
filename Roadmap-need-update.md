This below content is old repo, https://github.com/Astroua/CARTAvis/wiki/Roadmap, and is edited on 17 Feb 2016. Need update.  
***

### some release note:
https://github.com/Astroua/CARTAvis/releases

**v0.6**
Integration with CASA image analysis libraries

Release 0.6.0 number of bug fixes and integration with CASA image analysis libraries. When compiling, one has to be make sure that wcslib and cfirtsio libraries are in synch (same version) between CARTA and CASA builds.

**v0.6.1

Number of bug fixes, asynchronous histogram

**v0.6.2
Memory leaks fixed, selenium tests, new scripted client commands, other small fixes

--

The below content was updated on on 17 Feb 2016, need upate.
Origin: https://github.com/Astroua/CARTAvis/wiki/Roadmap

**Roadmap:**

## v0.6

*  Current state of `susan` branch gets merged in.

## v0.6.1
*  Profile UI pass
*  Stability and performance pass
    *  RAM = 3x image size?
    *  Max simultaneous user load review and impact
*  Big data load
    *  Histogram defaults

## v0.6.2 (last release, 07, Jun 2016)
*  Qt save features to grab PDF / PNG
*  CASA build integration
*  `cartaview` CASA task finalization
*  UI pass
*  Code review process hands off to CASA project

## v0.7
*  ROIs
   *  Parser of CASA and ds9 regions
   *  GUI interactions with regions
*  Asynchronous histogram
*  Full profile tool
    *  Profile generation from different stats
    *  Profile fitting

## v0.8
*  Image display features for images without the same coordinate grids.  
*  Prototype `aplpy` deployment.

## v1.0
*  Performance pass of v0.8 and handoff to NRAO.

## v1.1
*  Abstraction of the export for different data types into a metapackage
*  PV slicing
