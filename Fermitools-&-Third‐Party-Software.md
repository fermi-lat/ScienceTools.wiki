# Dependency Changes in the Fermitools

The Fermitools have incorporated a large number of dependencies as "vendored" packages.  What this means is that the code for these third-party dependencies is compiled into the Fermitools' libraries at build time as opposed to being externally linked.  Therefore, the routines in these packages used by the tools are now distributed as a part of the tools themselves and the full libraries for these dependencies are no longer a part of the Fermitools' installation. 

The full list of affected packages is shown below:
* clhep
* cppunit
* f2c
* fftw
* gsl
* healpix_cxx
* wcslib
* xercesc (vendored on Mac Only)

If you need access to any of these libraries, you can install them alongside the Fermitools using conda.  For example, with the environment containing the tools active you can run `conda install -c conda-forge xerces-c` to install the xerces-c package in your environment and make those libraries available for use.  Installing these packages alongside the tools should cause no problems with the functioning of the tools themselves, as the tools do not reference them in any way.

# ROOT
Fermitools no longer depends on CERN's ROOT package.

In order to run fermitools alongside ROOT, install fermitools version 2.2.11 or later. For example:

`mamba create -n fermi-root -c conda-forge -c fermi fermitools root`

Any number of extra packages can be installed with the tools in this way.