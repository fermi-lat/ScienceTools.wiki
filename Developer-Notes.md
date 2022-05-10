# Development suite for local Sciencetools Builds.

Here I will document my steps to prepare a development evironment for the Sciencetools with an eye towards releasing a new version of the conda Fermitools package.

## Check out the code and submodules

`git clone -b cmake-update --recurse-submodules -j8 git@github.com:fermi-lat/ScienceTools.git`

The `-b` flag checks out the target 'cmake-update' branch. The `--recurse-submodules -j8` flag tells git to also get the attached submodules and do so in parallel with 8 jobs. The repo url `git@github.com:fermi-lat/ScienceTools.git` uses an ssh protocol checkout which requires you as a developer to setup ssh keys with github in advance.

## Update the submodules

Submodules defined here are checked out as detached HEAD repositories under `ScienceTools/src/` To reattach their heads efficiently:
```
cd ScienceTools
```

Use the ssh git protocol:
```
git submodule foreach 'git remote -v set-url origin git@github.com:fermi-lat/$(basename $(pwd)).git ||:'
```

Re-attach the heads:
```
git submodule foreach 'git checkout cmake-update ||:'
```

Pull and merge any upstream changes, this is probably more useful later on.
```
git submodule update --remote --merge
```

## Create a conda development environment 

With a fully set up conda environment you can install the needed build-time dependencies
from the provided conda environment file in `environments/fermitools-build.yml`

```bash
conda env create -n fermi-build -f environments/fermitools-build.yml
conda activate fermi-build
```

You may want to add and use the conda compilers package.

``` bash
conda install -n fermi-build -c conda-forge compilers
```


## Add a new submodule package

Let's add modelEditor as a submodule be sure to use the https protocol so members of the public and the CI pipeline can checkout the code too:
```
git submodule add https://github.com/fermi-lat/modelEditor.git src/modelEditor
```

Next let's add a new branch to modelEditor and push it back to github.
```
cd src/modelEditor
git checkout -b cmake-update
```

Next we edit modelEditor and push some commits.

```
<software engineering goes here>
<git commit stuff>
```


Make the local git protocoal ssh and push the new branch back to github.
```
git remote -v set-url origin git@github.com:fermi-lat/modelEditor.git
git push --set-upstream origin cmake-update
```

Let's set the ScienceTools repo to track the `cmake-update` branch of modelEditor.
```
cd ../../
git submodule set-branch --branch cmake-update src/modelEditor
```

Now let's push all the submodule changes and our top-level changes to ScienceTools
```
git commit -am "Add modelEditor"
git push  --recurse-submodules=on-demand
```

## Develop in a submodule

To publish commits in a submodule and have it tracked by the Sciencetools you need to add and push the commit in the submodule, then `cd` to Sciencetools and commit and push the new changes there too. This way, Sciencetools knows that it needs the submodule to track the new SHA, rather than the old one that it's already tracking. A `git status` in Sciencetools will let you know if your submodule changes are out-of-sync with what the Sciencetools is meant to track.

If you do not commit and push new tracking changes for Sciencetools submodules, later `git clone` attempts to pull the tools won't track your changes, even if they're on your target branch. To learn more about git submodule see here: `https://git-scm.com/book/en/v2/Git-Tools-Submodules`

Hurray!

## Use Cmake to build the ScienceTools

The Fermitools has moved to using CMAKE for its build system. When paired with conda for
dependency package management this provides robust and well-supported system for
cross-compliling the tools on differing host and target systems.

The build process is split into two steps. **Generation** is similar to a `configure` step;
The host system is polled for needed attributes, programs, and libraries and a Makefile
system is created. The **Build** stage then executes the generated Makefile system to
compile all the Fermitools targets.

Assuming your dependencies are installed and system compilers are all in the local
`$PATH` you can generate a build system by executing the following command from within
the ScienceTools directory:

```bash
cmake -S . \
-B RelWithDebInfo \
-DCMAKE_BUILD_TYPE=RelWithDebInfo \
-DCMAKE_INSTALL_PREFIX="" 
```

This locates needed dependencies and prepares a release build with debug symbols
in the 'RelWithDebInfo' directory. To compile the system now run:

```bash
cmake --build RelWithDebInfo --parallel
```

Optionally you can install the tools in your `CMAKE_INSTALL_PREFIX` with

```bash
cmake --build RelWithDebInfo --parallel --target=install
```