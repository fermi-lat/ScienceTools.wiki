
The release of each version of the Fermitools will be announced on the fermi-soft mailing list. Please see the [FSSC's instructions](https://fermi.gsfc.nasa.gov/ssc/library/newsletter/) on subscribing to it and other Fermi mailing lists that may be of interest. 

## 2.5.4 (2026-12-16) ##

An updated version (2.5.4) of the Fermitools is now available.  This release includes a large number of outstanding bug fixes addressing issues identified in both internal testing and user reports.  Additional user-facing updates include compatibility with python 3.12, additional distribution via the brew package manager, and native gtlike plotting capabilities using the matplotlib library.

Please note that the brew distribution method for the Fermitools is currently considered "experimental" and issues using that build with other packages may arise more frequently until the distribution is more mature.  See the Additional Notes section for more information.

The Fermitools **no longer supports** installations on MacOS Intel machine (x86_64 architecture).  See the Additional Notes section for more information.

**GTBURST USERS:** After updating the Fermitools, users of gtburst should run the self-updater in the software to apply the most recent patch to fix a download timeout issue identified by the gtburst development team.

### Updates and Build System Improvements
- **Fermitools is now distributed via the Brew Package Manager in addition to the Conda Package Manager**.
- Python 3.12 is now supported.
- The version of the Fermitools used to generate output files is now printed as a string value for the CREATOR keyword in the FITS file headers.
- Fermitools' python interface now supports the use of pathlib.Path objects when providing paths as input.
- NewMinuit handling has been implemented to support retrieval of the convergence status via python call in a similar way as Minuit (see [optimizers #18](https://github.com/fermi-lat/optimizers/issues/18)).
- Additional memory and runtime tests have been implemented for Likelihood.  These will be used internally by the FSSC as part of our ongoing optimization efforts.
- Various updates have been made to increase codebase compliance with the C++ 17 standard.
  
### Bug Fixes
- [ScienceTools #102](https://github.com/fermi-lat/ScienceTools/issues/102) Calling the pyLikelihood StApp attributes directly now works as intended and no longer throws an AttributeError.
- [ScienceTools  #103](https://github.com/fermi-lat/ScienceTools/issues/103) Error parameter serialization is now properly handled via the xml parser.
- [ScienceTools  #107](https://github.com/fermi-lat/ScienceTools/issues/107) BinnedAnalysis no longer issues a core dump in certain cases when run on RHEL8 systems.
- [ScienceTools #112](https://github.com/fermi-lat/ScienceTools/issues/107) Handling has been implemented to prevent continuation characters from being printed in the VALUE column of output FITS files when comment strings exceed the 80 character limit.
- [Likelihood #133](https://github.com/fermi-lat/Likelihood/issues/133) Using the plotting=yes option when calling gtlike from the command line now works as intended on both Linux and MacOS systems.
- [Likelihood #150](https://github.com/fermi-lat/Likelihood/issues/150) A bug causing large runtime differences in diffuse response generation between releases 2.5.1 and 2.5.3 has been patched.

### Additional Notes
#### Brew Distribution
To install the Fermitools via the Brew Package Manager, run 
`brew tap fermi-lat/fermitools`
`brew install fermitools`
If you have not added this tap before you will need to allow brew to trust the tap repository before it will allow the installation.
If using the Fermitools with another package, such as Fermipy, it is important to make sure that the correct installation of python is being used for package installation.  To print the path of the python executable that brew has paired with Fermitools, use the command
`"$(brew --prefix fermitools)/libexec/bin/python"`
#### MacOS Intel machine deprecation
The FSSC will no longer provide a version of the Fermitools compatible with MacOS Intel machines (x86_64 architecture).  This is due to the September release of MacOS 27 which no longer supports the x86_64 architecture (Intel Macs) and the greatly increased difficulty of generating, maintaining, and supporting these builds.  We will be maintaining access to older released versions of the tools that have been built for x86_64 MacOS. However, starting with Fermitools 2.5.4 we will only be releasing and supporting x86_64 architecture binaries for Linux machines as well as arm64 (Apple Silicon i.e. M1/M2/M3/etc) Macs.   

## 2.5.3 (2026-07-31) ##

An updated version (2.5.3) of the Fermitools is now available.  This update is a patch to fix a critical bug preventing the accurate generation of radial gaussian and radial disk source maps as well as patching a performance issue affecting analysis using Fermipy.

### Bug Fixes
- [Likelihood #147](https://github.com/fermi-lat/Likelihood/issues/147) resolved.  Proper handling for radial gaussian and radial disk source maps has been restored.  These cases will no longer produce empty source maps.
- [Likelihood #148](https://github.com/fermi-lat/Likelihood/issues/148) fixed.  Code that uses in-place parameter scans when generating source maps (as opposed to deleting and re-adding sources at trial points) will now see performance improvements.

## 2.5.2 (2026-07-29) ##

An updated version (2.5.2) of the Fermitools is now available.  This update includes a number of user reported bug fixes and several backend library updates and changes.  These changes include the removal of the Xerces-C XML parsing interface and its replacement with the header-only rapidXML interface, moving from python 3.11 to 3.12, and a range of bug fixes reported by users as well as FSSC team members.

### Updates and Build System Improvements
- Xerces-C has been removed and replaced with the much more lightweight header-only rapidXML interface.  This removes a very large and unwieldy package from the Fermitools dependency tree and makes the xmlBase package the central code repository for all XML parsing api calls.  
- Minimum required python version moved from 3.11 to 3.12.
- Minimum supported numpy version moved to numpy >=2.0.
- Minimum supported astropy version moved to astropy >=7.0.
- Gtburst
  - Light Curve's displayed time interval for LAT data can now be changed via textboxes instead of being fixed at +-1000s.
  -  The time of a selected event is now shown along with its other information when clicking a photon in the interactive photon display.
  - A new window at the end of the likelihood analysis lists all photons with >90% probability of being associated with the GRB.

### Bug Fixes
- [astro #17](https://github.com/fermi-lat/astro/issues/17) resolved.  Hard altitude cut-off has been changed to allow for more leeway before throwing an error.  Specifically, the abs value difference from 500km in the cutoff was changed from 50 to 100.
- GtBurst window no longer launches minimized instead of in the foreground. 
- [Likelihood #29](https://github.com/fermi-lat/Likelihood/issues/29) fixed.  Source maps generated by gtsrcmaps now include the WCS keywords in the image extension headers.
- [Likelihood #140](https://github.com/fermi-lat/Likelihood/issues/140) partially resolved.  Documentation has been updated to make the user aware of the issues around the corner-case of using pixel sizes less than half a degree for unbinned analysis of point sources.  However, code updates still need to be made.
- [Sane #3](https://github.com/fermi-lat/sane/issues/3) Pull request approved to allow for numpy 2.0 or newer compatibility.
- [ScienceTools #31](https://github.com/fermi-lat/ScienceTools/issues/31) resolved.  Vendored cfitsio calls no longer throw a segfault when being called on MacOS machines.

### Additional Notes
#### pyLikelihood Interface Changes
Due to a slight change in how Python handles leading underscore convention in calls, it was necessary for several definitions for calls within the pyLikelihood package to be updated.  For those with custom python scripts that interact with the pyLikelihood package directly a helper script has been included with this tool release to assist with updating legacy scripts to use the new definitions.  For more information, see the script (`pyInterface-updater.py`) and its associated readme file (`pyInterface-updater_README`) in the `$CONDA_PREFIX/share/fermitools/utils` directory after installing the tools.
The README and script can also be found in the [ScienceTools GitHub repository](https://github.com/fermi-lat/ScienceTools/tree/master/recipe/utils).

#### Dependency Minimum Versions
This release of the tools has updated the minimum required versions of Python, Numpy, and Astropy.  The tools _will not_ work properly if versions of these dependencies are below the new version threshold.  Users installing or upgrading via conda should have these updates managed for them but users with custom environments should be aware of these constraints.  See the Updates section above for the new requirements.  

## 2.5.1 (2025-12-18) ##

Patch of 2.5.0 to include an update to the gtexpcube2 fhelp file that was not included in the previous release.

## 2.5.0 (2025-12-18) ##

An updated version (2.5.0) of the Fermitools is now available.  A large number of changes have been made focusing on resolving issues with dependencies, internal tool testing and validation, and resolving outstanding issues.  These changes include packaging a set of external dependencies with the tools for improved build and installation performance, a range of bug fixes and enhancements to backend code, and a complete overhaul of the FSSC build system.  

### Updates and Build System Improvements
- The FSSC now distributes the compiled dependency libraries within the Fermitools.  These no longer need to be added via package manager when installing the tools:
  - clhep
  - cppunit
  - f2c
  - fftw
  - gsl
  - healpix_cxx
  - wcslib
  - xercesc
- The FSSC completely overhauled the Fermitools build and validation pipeline and has switched over to a Github Actions based system from Azure.  This has provided the following enhancements:  
  - Fermitools build and upload time is over twice as fast.
  - Automated test coverage has greatly increased and now incorporates additional testing based on the FSSC analysis threads.
  - Fermipy compatibility testing has been incorporated into the FSSC build and validation pipeline.
  - Maintenance required for the pipeline has been greatly decreased by streamlining the structure.
- Documentation has been moved to https://github.com/fermi-lat/ScienceTools/wiki. The old wiki associated with the Fermitools-Conda repository will no longer be updated and should be used only for legacy builds.
- **The following tools have been deprecated:**
  - gtophase
  - gtpphase
  - gtephem
  
### Bug Fixes
- [SolarSystemTools #5](https://github.com/fermi-lat/SolarSystemTools/issues/5) resolved.  The issue where gtltcubesun would throw a segmentation fault when calculating a moving target livetime cube on linux-based machines has been fixed.
- [Likelihood #81](https://github.com/fermi-lat/Likelihood/issues/81) has been confirmed as resolved and closed.
- [Likelihood #127](https://github.com/fermi-lat/Likelihood/issues/137) has been confirmed as resolved and closed.
- [Likelihood #138](https://github.com/fermi-lat/Likelihood/issues/138) has been addressed with a short-term fix.  The input parameter `evtype` must now be specified by the user when calling the tool due to a bug identified in the tool's automatic event type selection from the input counts map file.  This will be patched fully in the next release.  **Users should take care to select the appropriate evtype for their analysis when using this tool.**
- [Fermitools-conda #162](https://github.com/fermi-lat/Fermitools-conda/issues/162) resolved and ST_version.py now reports correct versioning information.

### Additional Notes
The following issues have now been closed due to either being superseded, fixed with interim OS/third party dependency updates, or were found to be no longer applicable to the current codebase.  If you believe an issue to be closed in error **please check the issue for linked superseding issues** and, if there are none, reopen the issue and contact the FSSC:
  - [astro #4](https://github.com/fermi-lat/astro/issues/4)
  - [astro #5](https://github.com/fermi-lat/astro/issues/5)
  - [ci #14](https://github.com/fermi-lat/ci/issues/14)
  - [Fermitools-conda #56](https://github.com/fermi-lat/Fermitools-conda/issues/56)
  - [Fermitools-conda #137](https://github.com/fermi-lat/Fermitools-conda/issues/137) 
  - [Fermitools-conda #158](https://github.com/fermi-lat/Fermitools-conda/issues/158)
  - [Fermitools-conda #163](https://github.com/fermi-lat/Fermitools-conda/issues/163)
  - [Fermitools-conda #168](https://github.com/fermi-lat/Fermitools-conda/issues/168)
  - [fermitools-fhelp #2](https://github.com/fermi-lat/fermitools-fhelp/issues/2)
  - [Likelihood #32](https://github.com/fermi-lat/Likelihood/issues/32)
  - [Likelihood #54](https://github.com/fermi-lat/Likelihood/issues/54)
  - [Likelihood #65](https://github.com/fermi-lat/Likelihood/issues/65)
  - [Likelihood #68](https://github.com/fermi-lat/Likelihood/issues/68)
  - [Likelihood #95](https://github.com/fermi-lat/Likelihood/issues/95)
  - [Likelihood #106](https://github.com/fermi-lat/Likelihood/issues/106)
  - [Likelihood #111](https://github.com/fermi-lat/Likelihood/issues/111)
  - [Likelihood #126](https://github.com/fermi-lat/Likelihood/issues/126)
  - [modelEditor #6](https://github.com/fermi-lat/modelEditor/issues/6)
  - [orbitSim #4](https://github.com/fermi-lat/orbitSim/issues/4)
  - [orbitSim #5](https://github.com/fermi-lat/orbitSim/issues/5)
  - [orbitSim #6](https://github.com/fermi-lat/orbitSim/issues/6)
  - [ScienceTools #14](https://github.com/fermi-lat/ScienceTools/issues/14)
  - [ScienceTools #15](https://github.com/fermi-lat/ScienceTools/issues/15)
  - [st_stream #3](https://github.com/fermi-lat/st_stream/issues/3)

## 2.4.0 (2025-04-21) ##

An updated version (2.4.0) of the Fermitools is now available.  Improvements focus on resolving issues with outdated dependencies and improving compatibility (e.g., Astropy).  This release also includes a range of bug fixes, enhancements to backend code, and updates to the build system. 

### Updates and Build System Improvements
* Python updated to 3.11.11.
* Astropy updated to 7.0.1.
* Compatible with Fermipy version 1.4.0. 
* Removed  pkgconfig  dependency.
* Updated build pipeline across all Fermitools submodules.

### Bug Fixes
* The likelihood plotting engine has been overhauled.  The crash with interactive gtlike plotting on MacOS has been fixed ([Issue 88](https://github.com/fermi-lat/Likelihood/issues/88)).  Linux plotting issues remain unresolved.
* Fixed an issue within gtorbsim that prevented the rocking profile from accurately propagating through the mission week ([Issue 169](https://github.com/fermi-lat/Fermitools-conda/issues/169)).
* Fixed likelihood scan() crash if fix_src_pars = True ([Issue 22](https://github.com/fermi-lat/pyLikelihood/issues/22)).
* Fixed issue with likelihood not properly handling memory clean up with the delete_local_fixed ([Issue 90](https://github.com/fermi-lat/Likelihood/issues/90)) and save_all_srcmaps flags ([Issue 127](https://github.com/fermi-lat/Likelihood/issues/127)).
* Fixed deactivation issue ([Issue 142](https://github.com/fermi-lat/Fermitools-conda/issues/142)).
* Addressed Numpy datatype deprecation errors in all relevant code locations ([Issue 143](https://github.com/fermi-lat/Fermitools-conda/issues/143)).
* Fixed skymaps module import ([Issue 18](https://github.com/fermi-lat/ScienceTools/issues/18)).
* Gtburst has several changes:
	* Various fixes to work with newer versions of Python, Matplotlib, and other packages. 
	* The "-fast" option is now enabled by default and no longer available.  The "-gui" option can be used to revert to the old behavior. 
	* "Make spectra for XSPEC" function has been fixed.  
	* The Various fixes to work with newer versions of Python, Matplotlib, and other packages. 
	* The "-fast" option is now enabled by default and no longer available.  The "-gui" option can be used to revert to the old behavior. 
	* "Make spectra for XSPEC" function has been fixed.  
	* “Interactively recenter the ROI” has been disabled.

## 2.2.0 (2022-06-21) ##

This release is primarily aimed at solving problems that have made the Fermitools difficult to build and led to installation problems and lengthy installation times due to dependency resolution and dependency conflicts.  These goals were primarily achieved by removing CERN's ROOT package from the Fermitools, which was the source of many of these issues. 

### Features
* **Removed Root and Root-dependent features**
  * Standalone MINUIT2 optimizer implemented
  * Skymaps package removed
  * Pulsar and GRBObs models have been removed from gtobssim
* Astropy will default to the latest version (currently 5.1 on release)
* Python upgraded to 3.9
* Native ARM builds for Apple M1 processors available

### Bug Fixes
* libCLHEP: Cannot open shared object file error fixed ([Issue #107](https://github.com/fermi-lat/Fermitools-conda/issues/107))
* ModelEditor Tk callback error fixed ([Issue #97](https://github.com/fermi-lat/Fermitools-conda/issues/97))
* Padding of PSF containment for diffuse sources adjusted to address ([Issue #103](https://github.com/fermi-lat/likelihood/issues/103)
* Fixed issue with gtburst overwriting files when downloading multiple files from the LAT data server ([gtburst PR #7](https://github.com/fermi-lat/pyBurstAnalysisGUI/pull/7))
* PFILES environment variable now sets correctly in csh activation script


## 2.0.8 (2021-01-20) ##

### Features
* All spectral models available in Likelihood are now accessible in pyLikelihood (https://github.com/fermi-lat/Fermitools-conda/issues/66)
* New recommendations in [Troubleshooting] (https://github.com/fermi-lat/Fermitools-conda/wiki/Troubleshooting)have been made to resolve issues with dependency management hanging (https://github.com/fermi-lat/Fermitools-conda/issues/100)

### Bug Fixes
* Import errors related to a CLHEP version mismatch have been fixed (https://github.com/fermi-lat/Fermitools-conda/issues/100)
* An issue with GuassianError in logLikelihood apply an incorrect offset has been fixed (https://github.com/fermi-lat/Likelihood/issues/89)
* Floating point exception that occurred when gtsrcmaps encountered a pixel with zero exposure has been fixed (https://github.com/fermi-lat/Likelihood/issues/83)
* Issue with setting PFILES path in the csh activation script has been fixed (https://github.com/fermi-lat/Fermitools-conda/issues/96)

## 2.0.0 (2020-09-21) ##

### Features 
* **The Fermitools have been updated to use Python 3.  Python 2 has been sunset and is no longer supported.**
* The CALDB has been updated to add P8R3_V3 IRFs.
  * These IRFs use an in-flight calibration method to change the PSF event type effective area (as a function of energy and incidence angle) in order to improve the agreement between the observed and predicted numbers of events.
  * Please see that caveats at https://fermi.gsfc.nasa.gov/ssc/data/analysis/LAT_caveats.html.
  * Removed behavior that would automatically change selected IRFs to the latest version if only the version string had changed (e..g., change a call to P8R3_V2 IRFs to P8R3_V3).  Added a warning if you are using an old version of the IRFs. 
* Added the PLSuperExpCutoff4 model.
* ROOT has been updated to ROOT6. ROOT5 support has been deprecated.
* Fermitools now compiled with Conda provided compilers (`gcc 7.5.*` and `Clang 9.*`)
  * `condaforge/label/cf201901` label replaced with `condaforge` in the Fermitools install command

### Bug Fixes
* Unnecessary warning messages about unspecified parameters have been fixed
* Error thrown when attempting to use weighted likelihood with single energy bin analysis has been fixed
* Conda FFTW3 headers are now handled properly
* A bug creating extra unneeded keyword headers has been fixed
* Overflow handling in the PLSuperExpCutoff3 model has been improved
* Fixed error caused by nonvirtual destructor definition in FitScanner (https://github.com/fermi-lat/Likelihood/pull/78)
* Par files for gteffbkg, gttsmap, gttscube, and gthealcube now properly include the edisp_bins parameter (https://github.com/fermi-lat/Likelihood/issues/55)
* Bug fixed in Gaussian Error that was causing an issue with offsets in logLikelihood (https://github.com/fermi-lat/Likelihood/issues/89)
* Issue with creating SEDs in unbinned mode fixed (https://github.com/fermi-lat/pyLikelihood/issues/16)
* Problem restoring likelihood objects in Python interface fixed (https://github.com/fermi-lat/Likelihood/issues/76 and https://github.com/fermi-lat/pyLikelihood/issues/19)
* Failure of gtexpmap fixed (https://github.com/fermi-lat/Likelihood/issues/70 and https://github.com/fermi-lat/Likelihood/issues/84) 


## 1.2.23 (2020-02-11) ##

### Features 
* NewMinuit can now report fit convergence status similar to that for Minuit (https://github.com/fermi-lat/optimizers/issues/6)
* Added new PLSuperExpCutoff3 model.
* Added support for RadialDisk model to ModelEditor (https://github.com/fermi-lat/Fermitools-conda/issues/51)

### Bug Fixes
* Fixed convergence issues reported in (https://github.com/fermi-lat/Likelihood/issues/51)
* RHEL6 support restored (https://github.com/fermi-lat/Fermitools-conda/issues/50)
* Parameter files have been updated to properly handle Energy Dispersion update options.

## 1.2.1 (2019-10-04) ##

### Bug Fixes
 * A bug which was preventing updated parameter files from installing has been fixed.

## 1.2.0 (2019-10-03) ##

### Features
 * The release contains a major update to the implementation of the energy dispersion correction method in the Fermitools.  It can now take into account the interplay between the energy dispersion and PSF.  Please read the [usage recommendations and details](https://fermi.gsfc.nasa.gov/ssc/data/analysis/documentation/Pass8_edisp_usage.html) and the caveats below. 
 * A new tool called [gtdrm](https://raw.githubusercontent.com/fermi-lat/fermitools-fhelp/master/gtdrm.txt) has been added. It estimates the energy dispersion matrix for the energy binning that you are using and can be used to evaluate the size of the effect and help you decide how many bins to use. 

### Bug Fixes
 * Updated the [fhelp](https://fermi.gsfc.nasa.gov/ssc/data/analysis/scitools/references.html) files to add missing parameters.
 * Restored the "modeleditor" wrapper around ModelEditor.py that was missing from previous  Fermitools releases. 

### Caveats
 * The gtobssim cannot use the energy dispersion correction method implemented in this release but can still use the previous correction method.
 * Any gtlike and pyLikehood analysis with edisp_bins > 0 using a source map file or exposure map file that does not include the extra energy bins will abort and give you a message explaining that you need to remake the offending file.
 * You may encounter a "missing parameter" error due to the addition of the edisp_bins parameter in several likelihood tools.  You should remove the old parameter files (usually in your $HOME/pfiles directory).  Running the tool again will install an updated parameter file.

## 1.0.10 (2019-07-15)

### Features
  * Added PLSuperExpCutoff2 model to modeleditor (https://github.com/fermi-lat/modelEditor/issues/2)

## 1.0.9 (2019-07-01)

### Bug Fixes
  * Fixed critical interface issue with Fermitools version reporting in pyLikelihood (https://github.com/fermi-lat/Fermitools-conda/issues/37)

## 1.0.7 (2019-06-19)

### Bug Fixes
  * Fixed compilation error in the SolarSystemTools (https://github.com/fermi-lat/SolarSystemTools/issues/2)
  * Fixed ST_Version method to work correctly with Fermipy in pyLikelihood (https://jira.slac.stanford.edu/browse/LK-160)

### Features
  * Added PLSuperExpCutoff2 model to gtexposure (https://github.com/fermi-lat/pyExposure/issues/1)

## 1.0.5 (2019-05-21)

### Bug Fixes
  * Fixed "Wrong number or type of arguments" error in BinnedAnalysis (https://github.com/fermi-lat/Likelihood/issues/41)
  * Fixed activation problem for tcsh and csh with recent conda release (>4.6.12) (https://github.com/fermi-lat/Fermitools-conda/issues/34)

## 1.0.2 (2019-04-22)

### Bug Fixes
  * gtsrcmaps has been patched to prevent PSF extrapolation from going outside of range near the edge of large regions of interest

## 1.0.1 (2019-03-06)

Due to conda-forge changes, the label cf201901 is currently required during installation to avoid mismatched symbol errors. See the [Installation Instructions](https://github.com/fermi-lat/Fermitools-conda/wiki/Installation-Instructions) and [User Notes](https://github.com/fermi-lat/ScienceTools-conda-recipe/wiki/User-Notes) for more details. We hope to make this unnecessary for the next release of the Fermitools.

### Improvements

* Likelihood:
  * SummedLikelihood handling of priors has been improved.
  * ModelMap file writing has been made more efficient.
  * apply_psf and apply_exposure options moved to XML SpatialModel block.
  * Added GaussianError class to as a possible implementation of priors on parameters.
  * Switches added to turn on/off PSF convolution and exposure on a source by source basis.
* gtmodel : Added phased_expmap parameter.
* pointlike: A number of updates to bring it up to date with the latest development changes.
* Implemented various C++17 standard compliance updates.

### Bug Fixes

* gtsrcmaps now generates properly filled source maps.
* Likelihood: EblAtten bug fixed. Now the state of the underlying parameters is latched befored cloning.
* gtexpcube2: HEALPix ordering scheme in has been fixed.
* Astro package: Fixed error in Geodetic coordinate calculation.

## 1.0.0 (2018-10-15)

* Initial release
* Name change: The Fermi Science Support Center has opted to rename the version of the Fermi
ScienceTools that is released via the Conda package management system 'Fermitools'.  This
is to deliniate between the old binary/source tarball download releases (which will remain
'ScienceTools') and the Fermitools conda package.
* The primary goals of this release are to A) Transition to the Conda-based distribution system
and B) Release required irfs and isotropic templates for use with the concurrently
released P305 data set.
* New IRFs and Isotropic Templates are included in this release for use with P305 data.
* This release does NOT have updated Galactic Diffuse Models.  The FSSC recommends continuing to
use the current galactic diffuse model (gll_iem_v06.fits).  This model can be obtained from the
FSSC website or from the fermitools-data conda package.
* A number of compatibility changes and bug fixes were made to the codebase to accomodate the Conda
distribution system transition. 
* The ScienceTools/Fermitools codebase is now accessible via [fermi-lat github](https://github.com/fermi-lat). 