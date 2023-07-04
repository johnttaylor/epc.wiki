# Configure to build the `main` branch for on a Linux host
Start by copying the [Develop-Stage1-linux](https://github.com/johnttaylor/epc/wiki/Jenkins---Develop-Stage1-Linux-Build).  From the `Dashboard->GM6000` page, select `New Item` from the left hand menu and enter the `Develop-Stage1-linux` in the `Copy from` option, then click the `OK` button.
   * Do **NOT** use spaces in the project name.

_Note:_ Only the minimal configuration is show, i.e. additional configuration as needed can be added.

## General 
1. Select `GitHub` Project and enter the URL for the GitHub hosted project (without the tree/master or tree/branch part). 
1. Select `Restrict where this project can bed run` and enter the Linux Agent's name

   ![image](https://github.com/johnttaylor/epc/assets/10332392/66f14e65-34ac-4ebf-817b-18d298b741b3)

## Source Code Management
1. Select `Git`, enter the **SSH** clone URL for the repository, 
1. Enter the previous created SSH Key credentials (or click `Add` to create the credential)
1. Click the `Advance` button and enter the following for the _Refspec_ field:
   * `refs/heads/main:refs/remotes/origin/main`
1. Enter the following for the _Branch Specifier_ field:
   * `${GITHUB_BRANCH_HEAD_SHA}`

   ![image](https://github.com/johnttaylor/epc/assets/10332392/0b823acc-f03d-4650-adcb-c0ce76e6ecce)

## Build Triggers
**Note:** The trigger uses a `Cron` job to pull for changes in the GitHub repository.  This is required when the Jenkins server is behind a firewall and does not have a _public_ IP address on the internet (i.e. can't be notified directly by GitHub when a change occurs).

1. Select `GitHub Branches` 
1. Select `Hooks plus Cron with Persisted Data`
1. Set the _Crontab line_ to desired polled rate, e.g. once a minute: `* * * * *`
1. Add the following _Trigger Events`
   * `Branch Restrictions`
      * Select `Match branches against pattern criteria`
      * Enter `main` for the _Branch Names or Patterns_ field
   * `Hash Changed`
1. Accept the default `Experimental` options

   ![image](https://github.com/johnttaylor/epc/assets/10332392/bcabf18a-dfdc-4e8c-9f0f-23723f0c58c5)

## Build Environment
1. Select `Add timestamps to the Console Output`
1. Select `Terminate a build if it's stuck` and set the timeout to `60` minutes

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
1. Enter the down stream project to build: `Main-Stage2-windows`
1. Add the following _Trigger Parameters`
   * `Pass through Git Commit that was built`
   * `Predefined parameters` and then enter the following lines:
      ```
      MY_BUILD_NUMBER=0
      sha1=${sha1}
      ```
     

   ![image](https://github.com/johnttaylor/epc/assets/10332392/b24c0cf4-5c89-4460-956f-21d847878bb5)


## Set starting Build Number
1. Set the starting build to `2000000` by clicking the `-> Set Next Build Number` from the left hand menu.  Click [here](https://github.com/johnttaylor/epc/wiki/Jenkins---Build-Number) for more details about the build number




# Configure to build the `main` branch
Start by copying the [CI Build](https://github.com/johnttaylor/epc/wiki/Jenkins---CI-Build).  From the `Dashboard->GM6000` page, select `New Item` from the left hand menu and enter the `CI Build` in the `Copy from` option, then click the `OK` button.

   * Do **NOT** use spaces in the project name.

   ![image](https://github.com/johnttaylor/epc/assets/10332392/b88c4f9a-f1e5-4f22-a581-5f5a78afe8a6)


_Note:_ Only the configuration that is **different** from the CI build is shown.

## Source Code Management
1. Select `Git`, enter the **SSH** clone URL for the repository, and select the previous created SSH Key credentials (or click `Add` to create the credential).
1. Click `Advance` and name the repository
1. St the `Branches to build` to **`refs/heads/main`**
1. Click the `Add` button to the `Custom user name/e-mail address`
   1. Enter a GitHub user and email address.  This user/email address will be used by Jenkins when/if it pushes changes to GitHub 

   ![image](https://github.com/johnttaylor/epc/assets/10332392/88aeec92-a0f1-410f-8c6a-4dc49becb13c)

## Build Triggers
**Note:** The trigger uses a `Cron` job to pull for changes in the GitHub repository.  This is required when the Jenkins server is behind a firewall and does not have a _public_ IP address on the internet (i.e. can't be notified directly by GitHub when a change occurs).

1. Select `GitHub Pull Requests` with the following options
   * `Hooks plus Cron with Persisted Data`
   * Crontab line set to: `H/2 * * * *`
   * Trigger Events: `Pull Request Closed`
   * Accept the default `Experimental` options

   ![image](https://github.com/johnttaylor/epc/assets/10332392/c404835c-ddeb-4ff8-90c4-49fb92153c6d)

## Build Steps
**Note:** There is single batch/script file in the repository that is responsible for building and executing all unit tests.  In addition, the script builds the release and debug version of the target and simulator executables.  
1. Click the `Add build step` button and select `Execute Windows batch command`
2. Enter the name of the batch/script file that is responsible for building and executing the unit tests.  Pass the Jenkins `BUILD_NUMBER` and the keyword `MAIN` to the script.  The `MAIN` keyword is used to inform the batch/script file that the build is for the main branch.

   ![image](https://github.com/johnttaylor/epc/assets/10332392/c94b0e41-81b1-4fc0-b21e-89deaa676611)

## Post Build Actions
### Archive the artifacts
1. Click `Add post-build action` and select `Archive the artifacts`.  
1. Set the `Files to archive` field to: `_artifacts/*`

   ![image](https://github.com/johnttaylor/epc/assets/10332392/8e4bb6e6-689d-4e1a-b8c9-948145635499)

### Git Publisher
1. Click `Add post-build action` and select `Git Publisher`.  
1. Select `Push Only if Build Succeeds`
1. Click `Add Tag`
   1. Enter `MAIN-${BUILD_NUMBER}` for the `Tag to push` field
   1. Select `Create new tag`
   1. Set the `Target remote name` to the same name used when setting up the repository

   ![image](https://github.com/johnttaylor/epc/assets/10332392/385387e7-c468-43a0-bc4f-d509746fbe22)


## Set starting Build Number
1. Set the starting build to `3000000` by clicking the `-> Set Next Build Number` from the left hand menu.  Click [here](https://github.com/johnttaylor/epc/wiki/Jenkins---Build-Number) for more details about the build number