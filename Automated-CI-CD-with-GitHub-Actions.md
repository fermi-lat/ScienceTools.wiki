The Fermitools have been converted to use GitHub Actions workflows (from Azure) to automate the CI/CD system created by the fermi-lat developers from the Fermi Science Support Center at NASA's Goddard Space Flight Center.

<img width="934" height="413" alt="GHA-CICD-122025" src="https://github.com/user-attachments/assets/9d184256-6702-487d-9f37-6918add296a6" />

The Pipeline consists of 4 stages: 
    Setup, Build, Testing/Dashboard Reporting, and Notification (email/Slack). 

A single stage can run up to 4 parallel OS runners for : building and testing, other stages only need a single runner.
The following operating systems/architectures are supported:
    Macos-arm64, Macos-x86_64, Linux-arm64, and Linux-x86_64.

The CI/CD consists of the following components:
* Multiple Git Hub Actions reusable workflows, found under: ScienceTools/.github/workflows/
  * Main Workflow:      main-ci.yml
  * CI/CD Setup:          generate-setup.yml
  * Building:   
    * Conda Package:  build-pkg-conda.yml
  * Testing:    
    * All:                testing-conda-st-unit.yml
    * Label (rc/main):  testing-conda-fermipy.yml
  * Notification:           notify-slack.yml

* The Conda-build recipe is  found under ScienceTools/recipe.
      https://docs.conda.io/projects/conda-build/en/stable/concepts/recipe.html
* Slack channel: Fermi-LAT/#fermitools-pipeline
* Uses the following existing actions: 
  * actions/checkout@v4 : checkout code from Github
  * conda-incubator/setup-miniconda@v3 : Install conda in os runner
  * uibcdf/action-build-and-upload-conda-packages@main : Build Fermitools as a conda package
  * EnricoMi/publish-unit-test-result-action/linux@v2 : Handle test result reporting on GitHub Dashboard for Linux.
  * EnricoMi/publish-unit-test-result-action/macos@v2 : Handle test result reporting on GitHub Dashboard for macOS.
  * slackapi/slack-github-action@v2.1.1 :               Sent final status to our Slack portal.
  

# Prepare Dependencies

For the Conda builds, we are using the Miniconda version to create individual Python environments for building then for each testing step:  
The following environment files can be found under environments/
* Build:
  * fermitools-develop-linux.yml : Dependencies needed to build Fermitools locally and in on GitHub for Linux arm64/x86_64
  * fermitools-develop-osx.yml : Dependencies needed to build Fermitools locally and in on GitHub for Linux arm64/x86_64
* Testing
  * fermitools-testing.yml : Dependencies needed for our testing that gets ransomed for all baselines.
  * fermitools-fermipy.yml : Dependencies for testing the latest version of Fermipy.

# Build Stage
Conda-build uses the recipe from recipes/meta.yaml to build all OS/Architecture versions: Macos/Linux (Ubuntu) and x86_64/arm64.
The GitHub Action : uibcdf/action-build-and-upload-conda-packages@main runs the recipe and build.sh scripts under the recipe directory.
Currently we are uploading the conda package up to Anaconda so we can do "clean testings" in a new python environment. 

# Test Stage
Multiple testing workflows exist based on the build label (dev,rc,main):
* dev :
  * testing-conda-st-unit.yml: consists of the following tests scripts found under recipe/tests:
    * ST-unit-test 60 tests that run each submodules test_{submodule} script and checks its output for correct output.
    * ST-AGN-thread-test 
* rc/main: 
  * testing-conda-st-unit.yml: Same version as dev label
  * testing-conda-fermipy.yml: Downloads the latest Fermipy and runs the internal tests for that package.

GitHub Setting, Action Environments:
* Actions secrets and variables
  * Repository variables
    * BUILD_LABEL : rc