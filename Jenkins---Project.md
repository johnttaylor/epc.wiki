There are a minimum of 3 Jenkins _projects_ per build Host/platform that need to be created.  The project requires a Windows and Linux Host build machines, so there are 6 projects that get created.  The Jenkins projects are:


* [CI-Stage1-linux](https://github.com/johnttaylor/epc/wiki/Jenkins---CI-Build) project that builds Pull Requests for a Linux platform.  The CI build is triggered when a PR is submitted and when a PR has new commit.
* [CI-Stage2-windows](https://github.com/johnttaylor/epc/wiki/Jenkins---CI-Build) project that builds Pull Requests for Windows and target platforms.  The build is triggered when the _CI-Stage1-Linux_ build successfully completes.
* [Develop-Stage1-linux](https://github.com/johnttaylor/epc/wiki/Jenkins---Develop-Build) project that builds the `develop` branch for a Linux platform. The develop project is triggered when there is new code committed to the `develop` branch, i.e. when a PR is merged to `develop`.
* [Develop-Stage2-windows](https://github.com/johnttaylor/epc/wiki/Jenkins---Develop-Build) project that builds the `develop` branch for Windows and target platforms.. The build is triggered when the _Develop-Stage1-linux_ build successfully completes.

* [Main-Stage1-linux](https://github.com/johnttaylor/epc/wiki/Jenkins---Main-Build) project that builds the `master` branch for a Linux platform. The develop project is triggered when there is new code committed to the `main` branch, i.e. when `develop` is merged to `main`.
* [Main-Stage2-windows](https://github.com/johnttaylor/epc/wiki/Jenkins---Develop-Build) project that builds the `main` branch for Windows and target platforms.. The build is triggered when the _Main-Stage1-linux_ build successfully completes.

## Project Folder
A Jenkins folder is created to group the above build to together.  To create a folder, click `Dashboard->New item`, enter the folder name and then select `Folder` and click the `OK` button.
  * Do **NOT** use spaces in the folder name.

  ![image](https://github.com/johnttaylor/epc/assets/10332392/8db446b0-ba9f-47bc-a7b5-985bd382a251)


After the folder has been created, the dashboard view in Jenkins should look like similar to the screenshot below:

![image](https://github.com/johnttaylor/epc/assets/10332392/c770ff2e-68f0-4f91-8959-8ea7bd0d3c27)

## Create a Jenkins Project
1. Navigate to the Project folder, e.g. `Dashboard->GM6000`
1. Click `New item` in the left hand menu, enter the project name (e.g. `CIBuild`) and select `Freestyle project` and click the 'OK' button
   * Do **NOT** use spaces in the project name.

   ![image](https://github.com/johnttaylor/epc/assets/10332392/d228de15-f236-45bc-9e0a-a66805eda663)