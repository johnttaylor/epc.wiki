# Configure to build the `main` branch for a Window host
Start by copying the [Develop-Stage2-windows](https://github.com/johnttaylor/epc/wiki/Jenkins---Develop-Stage2-windows).  From the `Dashboard->GM6000` page, select `New Item` from the left hand menu and enter the `Develop-Stage2-windows` in the `Copy from` option, then click the `OK` button.
   * Do **NOT** use spaces in the project name.

   
_Note:_ Only the minimal configuration is show, i.e. additional configuration as needed can be added.

## General
1. Do **NOT** select `Discard old builds` 
1. Select `GitHub` Project and enter the URL for the GitHub hosted project (without the tree/master or tree/branch part). 
   ![image](https://github.com/johnttaylor/epc/assets/10332392/b1aaaef0-5a04-43b1-a7e8-617797df03c0)

1. Select `This project is parameterized
   1. Add the following `String Parameter`
      * `MY_BUILD_NUMBER`
   1. Add the following `String Parameter`
      * `sha1`
1. Select `Restrict where this project can be run`
   * Set the _Label Expression_ to `built-in`
   
   ![image](https://github.com/johnttaylor/epc/assets/10332392/7eadcec2-61ec-437f-aa99-8e78aa256f35)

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
----------------------------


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