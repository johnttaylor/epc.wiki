# Configure to build the `develop` branch for on a Linux host
Start by copying the [CI-Stage1-Linux](https://github.com/johnttaylor/epc/wiki/Jenkins---CI-Stage1-Linux-Build).  From the `Dashboard->GM6000` page, select `New Item` from the left hand menu and enter the `CI Build` in the `Copy from` option, then click the `OK` button.
   * Do **NOT** use spaces in the project name.

_Note:_ Only the minimal configuration is show, i.e. additional configuration as needed can be added.

## General 
1. Select `Discard old builds` and enter criteria.  Note: Recommend that development builds are only kept for a few months at the most.
1. Select `GitHub` Project and enter the URL for the GitHub hosted project (without the tree/master or tree/branch part). 
1. Select `Restrict where this project can bed run` and enter the Linux Agent's name

   ![image](https://github.com/johnttaylor/epc/assets/10332392/361ebd30-6d9f-40bb-be62-1156a9d5eeb1)

## Source Code Management
1. Select `Git`, enter the **SSH** clone URL for the repository, 
1. Enter the previous created SSH Key credentials (or click `Add` to create the credential)
1. Click the `Advance` button and enter the following for the _Refspec_ field:
   * `refs/heads/develop:refs/remotes/origin/develop`
1. Enter the following for the _Branch Specifier_ field:
   * `${GITHUB_BRANCH_HEAD_SHA}`
1. Click the `Add` button to the `Custom user name/e-mail address`
   1. Enter a GitHub user and email address.  This user/email address will be used by Jenkins when/if it pushes changes to GitHub 

   ![image](https://github.com/johnttaylor/epc/assets/10332392/2f37ce14-6342-46e5-8fa6-39db82ca6f40)

## Build Triggers
**Note:** The trigger uses a `Cron` job to pull for changes in the GitHub repository.  This is required when the Jenkins server is behind a firewall and does not have a _public_ IP address on the internet (i.e. can't be notified directly by GitHub when a change occurs).

1. Select `GitHub Branches` 
1. Select `Hooks plus Cron with Persisted Data`
1. Set the _Crontab line_ to desired polled rate, e.g. once a minute: `* * * * *`
1. Add the following _Trigger Events`
   * `Branch Restrictions`
      * Select `Match branches against pattern criteria`
      * Enter `develop` for the _Branch Names or Patterns_ field
   * `Hash Changed`
1. Accept the default `Experimental` options

   ![image](https://github.com/johnttaylor/epc/assets/10332392/bee7677d-eb3d-4df0-9b62-48822fa9d553)

## Build Environment
1. Select `Add timestamps to the Console Output`
1. Select `Terminate a build if it's stuck` and set the timeout to `20` minutes

   ![image](https://github.com/johnttaylor/epc/assets/10332392/88864979-7ec6-4351-a22e-44c344b84050)


## Build Steps
**Note:** There is single batch/script file in the repository that is responsible for building and executing all unit tests.  In addition, the script builds the release and debug version of the target and simulator executables.  

1. Click the `Add build step` button and select `Execute shell`
2. Enter the following command.  Note: The Jenkins `BUILD_NUMBER` is passed to the script.  The `BUILD_NUMBER` is the canonical build number for all software images in the project. For more details see [Jenkins Build Number](https://github.com/johnttaylor/epc/wiki/Jenkins---Build-Number)
   * `top/build_linux.sh $BUILD_NUMBER`

   ![image](https://github.com/johnttaylor/epc/assets/10332392/8d6bd528-5f6b-4385-93be-8bae0952839b)

## Post Build Actions
### E-mail Notification
1. Click `Add post-build action` and select `E-mail Notification`.  
2. Enter the email address of the technical lead and select `Send e-mail for every unstable build` and `Send separate e-mails to individual who broke the build` options

   ![image](https://github.com/johnttaylor/epc/assets/10332392/1ac82ac6-d2ce-47e4-b5f7-a1f52a07ce79)

### Trigger parameterized build on other projects
1. Click `Add post-build action` and select `Trigger parameterized build on other projects`.  
1. Enter the down stream project to build: `CI-Stage2-windows`
1. Add the following _Trigger Parameters`
   * `Pass through Git Commit that was built`
   * `Predefined parameters` and then enter the following lines:
      ```
      MY_BUILD_NUMBER=0
      GITHUB_PR_NUMBER=${GITHUB_PR_NUMBER}
      ```
     

   ![image](https://github.com/johnttaylor/epc/assets/10332392/98b5a929-72c2-4b3d-8953-c89cf24553af)


# Configure to build the `develop` branch
Start by copying the [CI Build](https://github.com/johnttaylor/epc/wiki/Jenkins---CI-Build).  From the `Dashboard->GM6000` page, select `New Item` from the left hand menu and enter the `CI Build` in the `Copy from` option, then click the `OK` button.
   * Do **NOT** use spaces in the project name.

   ![image](https://github.com/johnttaylor/epc/assets/10332392/657c5eaf-5d03-4876-a73b-a1a79165f2fe)


_Note:_ Only the configuration that is **different** from the CI build is shown.

## General
1. Select `Discard old builds` and enter criteria.  Note: The build artifacts will be deleted when old builds are discarded.

   ![image](https://github.com/johnttaylor/epc/assets/10332392/3600b239-1b81-4f56-8b8b-cbb9184c0d3c)


## Source Code Management
1. Select `Git`, enter the **SSH** clone URL for the repository, and select the previous created SSH Key credentials (or click `Add` to create the credential).
1. Click `Advance` and name the repository
1. Set the `Branches to build` to **`refs/heads/develop`**
1. Click the `Add` button to the `Custom user name/e-mail address`
   1. Enter a GitHub user and email address.  This user/email address will be used by Jenkins when/if it pushes changes to GitHub 

   ![image](https://github.com/johnttaylor/epc/assets/10332392/259a3f9b-da9a-42ae-a04e-cb907a4eba83)

## Build Triggers
**Note:** The trigger uses a `Cron` job to pull for changes in the GitHub repository.  This is required when the Jenkins server is behind a firewall and does not have a _public_ IP address on the internet (i.e. can't be notified directly by GitHub when a change occurs).

1. Select `GitHub Pull Requests` with the following options
   * `Hooks plus Cron with Persisted Data`
   * Crontab line set to: `H/2 * * * *`
   * Trigger Events: 
     * `Pull Request Closed`
     * `Description matched to pattern` trigger with a `Skip build phrase` of: `!MAIN` 
        * This is needed so that the develop build is **not** trigger when merging the develop-to-main Pull Request.
   * Accept the default `Experimental` options

   ![image](https://github.com/johnttaylor/epc/assets/10332392/64487e64-04cd-4b45-b3df-55cc3f95474e)

## Build Steps
**Note:** There is single batch/script file in the repository that is responsible for building and executing all unit tests.  In addition, the script builds the release and debug version of the target and simulator executables.  
1. Click the `Add build step` button and select `Execute Windows batch command`
2. Enter the name of the batch/script file that is responsible for building and executing the unit tests.  Pass the Jenkins `BUILD_NUMBER` and the keyword `DEVELOP` to the script.  The `DEVELOP` keyword is used to inform the batch/script file that the build is for the develop branch.

   ![image](https://github.com/johnttaylor/epc/assets/10332392/36249079-cac4-40f6-b303-586b5b955ffd)

## Post Build Actions
### Archive the artifacts
1. Click `Add post-build action` and select `Archive the artifacts`.  
1. Set the `Files to archive` field to: `_artifacts/*`

   ![image](https://github.com/johnttaylor/epc/assets/10332392/8e4bb6e6-689d-4e1a-b8c9-948145635499)

### Git Publisher
1. Click `Add post-build action` and select `Git Publisher`.  
1. Select `Push Only if Build Succeeds`
1. Click `Add Tag`
   1. Enter `DEVELOP-${BUILD_NUMBER}` for the `Tag to push` field
   1. Select `Create new tag`
   1. Set the `Target remote name` to the same name used when setting up the repository

   ![image](https://github.com/johnttaylor/epc/assets/10332392/29ca0d6f-b7e1-4404-8ff7-0a1db19789ac)

## Set starting Build Number
1. Set the starting build to `2000000` by clicking the `-> Set Next Build Number` from the left hand menu.  Click [here](https://github.com/johnttaylor/epc/wiki/Jenkins---Build-Number) for more details about the build number