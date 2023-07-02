# Configure to build Pull Requests for on a Windows host
_Note:_ Only the minimal configuration is show, i.e. additional configuration as needed can be added.

## General 
1. Select `Discard old builds` and enter criteria.  Note: Only minimal history for the Pull Requests builds needs to be kept.
1. Select `GitHub` Project and enter the URL for the GitHub hosted project (without the tree/master or tree/branch part). 

   ![image](https://github.com/johnttaylor/epc/assets/10332392/d6699145-e42a-49d1-a565-625e6c4a79f9)

1. Select `This project is parameterized
   1. Add the following `String Parameter`
      * `MY_BUILD_NUMBER`
   1. Add the following `String Parameter`
      * `GITHUB_PR_NUMBER`
1. Select `Restrict where this project can be run`
   * Set the _Label Expression_ to `built-in`
   
   ![image](https://github.com/johnttaylor/epc/assets/10332392/0bfac44f-d0d8-4c95-9c62-77e0256583da)

## Source Code Management
1. Select `Git`, enter the **SSH** clone URL for the repository, 
1. Enter the previous created SSH Key credentials (or click `Add` to create the credential)
1. Click the `Advance` button and enter the following for the _Refspec_ field:
   * `+refs/pull/${GITHUB_PR_NUMBER}/merge:refs/remotes/origin-pull/pull/${GITHUB_PR_NUMBER}/merge`
1. Enter the following for the _Branch Specificier_ field:
   * `origin-pull/pull/${GITHUB_PR_NUMBER}/merge`

   ![image](https://github.com/johnttaylor/epc/assets/10332392/d3f574cc-2d0f-465a-b169-0224290ba7c4)

## Build Triggers
**Uncheck** all build triggers

![image](https://github.com/johnttaylor/epc/assets/10332392/06724321-4a6d-4722-bf73-7db241443101)

## Build Environment
1. Select `Add timestamps to the Console Output`
1. Select `Terminate a build if it's stuck` and set the timeout to `60` minutes

   ![image](https://github.com/johnttaylor/epc/assets/10332392/88864979-7ec6-4351-a22e-44c344b84050)


## Build Steps
**Note:** There is single batch/script file in the repository that is responsible for building and executing all unit tests.  In addition, the script builds the release and debug version of the target and simulator executables.  

1. Click the `Add build step` button and select `Execute Windows batch command`
1. Enter the following command.  Note: Pass the _build number_ from the project's parameter list.
   * `top\build_all_windoze.bat %MY_BUILD_NUMBER%`
1. Click the `Add build` button and select `Execute Windows batch command`
1. Enter the following command.  _Note_: Replace the `c:\bin` path with the location of where the `cloc` executable was downloaded/stored.
   * `c:\bin\cloc-1.96.exe --exclude-lang=xml,md,py,txt --exclude-dir=_0test,Catch,Bsp --exclude-list-file=top\cloc-exclude-list.txt --by-file --xml --out=cloc.xml src`

   ![image](https://github.com/johnttaylor/epc/assets/10332392/0f30850d-6d83-4396-ae2b-05dc283144c3)

## Post Build Actions
### Archive Artifacts
1. Click `Add post-build action` and select Archive the artifacts`.  
2. Enter the following for the _Files to archive' field:
   * `_artifacts/*`

   ![image](https://github.com/johnttaylor/epc/assets/10332392/e114f0d4-fbe5-4682-ae43-841d6ea1da26)

### E-mail Notification
1. Click `Add post-build action` and select `E-mail Notification`.  
2. Enter the email address of the technical lead and select `Send e-mail for every unstable build` and `Send separate e-mails to individual who broke the build` options

   ![image](https://github.com/johnttaylor/epc/assets/10332392/1ac82ac6-d2ce-47e4-b5f7-a1f52a07ce79)

### Code Coverage Report
1. Click `Add post-build action` and select `Publish Cobertura Coverage Report`.
2. Enter the following for the `Corbetura xml report pattern`, select `Enable New API`, and accept the defaults for the `Advanced` options.
   * `**/tests/**/jenkins-gcovr.xml`

   ![image](https://github.com/johnttaylor/epc/assets/10332392/71d685bb-22e4-45b8-a19d-d704ea2ce861)

### SLOCCount Report
1. Click `Add post-build action` and select `Publish SCLOCCount analysis results`.
2. Enter `cloc.xml` in the `SLOCCount reports` field.

   ![image](https://github.com/johnttaylor/epc/assets/10332392/22c13a8b-961b-4040-972d-9d3e2e1dcfa8)
