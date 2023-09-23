# Configure to build Pull Requests for a Windows host
_Note:_ Only the minimal configuration is show, i.e. additional configuration as needed can be added.

## General 
1. Select `Discard old builds` and enter criteria.  Note: The build artifacts will be deleted when old builds are discarded.
1. Select `GitHub` Project and enter the URL for the GitHub hosted project (without the tree/master or tree/branch part). 

   ![image](https://github.com/johnttaylor/epc/assets/10332392/39b5f902-9d91-4adc-a75f-8b476ce5b069)

1. Select `This project is parameterized
   1. Add the following `String Parameter`
      * `MY_BUILD_NUMBER`
   1. Add the following `String Parameter`
      * `sha1`
1. Select `Restrict where this project can be run`
   * Set the _Label Expression_ to `built-in`
   
   ![image](https://github.com/johnttaylor/epc/assets/10332392/7eadcec2-61ec-437f-aa99-8e78aa256f35)

## Source Code Management
1. Select `Git`, enter the **SSH** clone URL for the repository, 
1. Enter the previous created SSH Key credentials (or click `Add` to create the credential)

1. Click the `Advance` button.
   * Enter `epc` in the `Name` field
   * Enter the following for the _Refspec_ field:
     * `refs/heads/develop:refs/remotes/origin/develop`
1. Enter the following for the _Branch Specifier_ field:
   * `sha1`
1. Click the `Add` button for _Additional Behaviors_ and select `Custom user name/e-mail address`
   * Enter the GIT user name and email address that will be used when publishing to the GIT repo

   ![image](https://github.com/johnttaylor/epc/assets/10332392/8ba5653f-47dd-4a64-9ba1-60cff4d7824b)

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
   * `top\build_all_windows.bat %MY_BUILD_NUMBER% DEVELOP`
1. Click the `Add build` button and select `Execute Windows batch command`
1. Enter the following command.  _Note_: Replace the `c:\bin` path with the location of where the `cloc` executable was downloaded/stored.
   * `c:\bin\cloc-1.96.exe --exclude-lang=xml,md,py,txt --exclude-dir=_0test,Catch,Bsp --exclude-list-file=top\cloc-exclude-list.txt --by-file --xml --out=cloc.xml src`

   ![image](https://github.com/johnttaylor/epc/assets/10332392/b9c42b63-97ff-43b4-ba5a-1b6b68969156)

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
2. Enter the following for the `Corbetura xml report pattern`
   * `**/tests/**/jenkins-gcovr.xml`
3. Do **not** select `Enable New API`
4. Accept the defaults for the `Advanced` options.

   ![image](https://github.com/johnttaylor/epc/assets/10332392/2574be9f-0996-4ec8-9d3e-e6843b06d1ac)

### SLOCCount Report
1. Click `Add post-build action` and select `Publish SCLOCCount analysis results`.
2. Enter `cloc.xml` in the `SLOCCount reports` field.

   ![image](https://github.com/johnttaylor/epc/assets/10332392/22c13a8b-961b-4040-972d-9d3e2e1dcfa8)

### Tag the build
1. Click `Add post-build action` and select `Git Publisher`.
1. Select `Push Only If Build Succeeds
1. Click `Add Tag`
   * Enter `DEVELOP-${MY_BUILD_NUMBER} in the _Tag to push` field
   * Select `Create New Tag`
   * Enter `epc` in the `Target remote name`.  Note: This is the _Name_ of the repository configured in the _Source Code Management_ step

   ![image](https://github.com/johnttaylor/epc/assets/10332392/fe67512a-e171-454d-bf8a-28c5db12bb4f)
