# Configure to build the `develop` branch
_Note:_ Only the minimal configuration is show, i.e. additional configuration as needed can be added.

Start by copying the 
## GitHub Project 
1. Select `GitHub` Project and enter the URL for the GitHub hosted project (without the tree/master or tree/branch part). 
   
   ![image](https://github.com/johnttaylor/epc/assets/10332392/93231c3e-2c68-40d9-b176-4bab20341d6d)

## Source Code Management
1. Select `Git`, enter the **SSH** clone URL for the repository, and select the previous created SSH Key credentials (or click `Add` to create the credential), and finally set the `Branches to build` to `**`

   ![image](https://github.com/johnttaylor/epc/assets/10332392/4ebcf0d9-a706-49a2-b814-68732ead8b02)

## Build Triggers
**Note:** The trigger uses a `Cron` job to pull for changes in the GitHub repository.  This is required when the Jenkins server is behind a firewall and does not have a _public_ IP address on the internet (i.e. can't be notified directly by GitHub when a change occurs).

1. Select `GitHub Pull Request` with the following options
   * `Hooks plus Cron with Persisted Data`
   * Crontab line set to: `H/2 * * * *`
   * Trigger Events: `Pull Request Opened`, `Commit Changed`
   * Accept the default `Experimental` options

   ![image](https://github.com/johnttaylor/epc/assets/10332392/bcc54b6a-6be0-4ff1-ab66-34f741065a07)

## Build Environment
1. Select `Add timestamps to the Console Output`
1. Select `Terminate a build if it's stuck` and set the timeout to `60` minutes

   ![image](https://github.com/johnttaylor/epc/assets/10332392/97374287-9302-4997-a6a7-1bd99253aa48)


## Build Steps
**Note:** There is single batch/script file in the repository that is responsible for building and executing all unit tests.  In addition, the script builds the release and debug version of the target and simulator executables.  
1. Click the `Add build step` button and select `Execute Windows batch command`
2. Enter the name of the batch/script file that is responsible for building and executing the unit tests.  Pass the Jenkins `BUILD_NUMBER` to the script.  The `BUILD_NUMBER` is the canonical build number for all software images in the project. For more details see [Jenkins Build Number](https://github.com/johnttaylor/epc/wiki/Jenkins---Build-Number)

   ![image](https://github.com/johnttaylor/epc/assets/10332392/2e1e486e-3cb3-4f4a-8964-370e0cd79a74)

## Post Build Actions
### GitHub PR: set PR status
1. Click `Add post-build action` and select `GitHub PR: set PR status`.  Accept all of the default options.

   ![image](https://github.com/johnttaylor/epc/assets/10332392/a9961835-cba0-493d-9e13-9304eef5a845)

### E-mail Notification
1. Click `Add post-build action` and select `E-mail Notification`.  
2. Enter the email address of the technical lead and select `Send e-mail for every unstable build` and `Send separate e-mails to individual who broke the build` options

   ![image](https://github.com/johnttaylor/epc/assets/10332392/1ac82ac6-d2ce-47e4-b5f7-a1f52a07ce79)


## Set starting Build Number
1. Set the starting build to `1000000` by clicking the `-> Set Next Build Number` from the left hand menu.  Click [here](https://github.com/johnttaylor/epc/wiki/Jenkins---Build-Number) for more details about the build number