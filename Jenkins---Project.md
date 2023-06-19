At a minimum 3 Jenkins _projects_ are created.  These projects are:
* [CI Build](https://github.com/johnttaylor/epc/wiki/Jenkins---CI-Build) project that builds Pull Requests.  The CI build is triggered when a PR is submitted and when a PR has new commit.
* [Develop branch](https://github.com/johnttaylor/epc/wiki/Jenkins---Develop-Build) project. The develop project is triggered when there is new code committed to the branch, i.e. when a PR is merged to develop.
* [Main branch](https://github.com/johnttaylor/epc/wiki/Jenkins---Main-Build)  project. The develop project is triggered when there is new code committed to the branch, i.e. when a PR is merged to main.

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