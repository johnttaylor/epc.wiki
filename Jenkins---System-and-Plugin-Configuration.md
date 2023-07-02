# System and Plugin configuration
**Note:** Not all options/plugins need to be configured.

1. Select `Manage Jenkins->System`

   ![image](https://github.com/johnttaylor/epc/assets/10332392/e56f557b-7ddc-4a5b-bcaa-6c9203a5d524)

## Jenkins URL and System email address
1. Set the Jenkins URL and System email address

   ![image](https://github.com/johnttaylor/epc/assets/10332392/a3153ea9-b1fd-4163-a7f6-04146bb94c61)

## GitHub Server
1. Configure access to the GitHub Server.  You select the previously created [PAT credential](https://github.com/johnttaylor/epc/wiki/Jenkins---PAT-Credentials)  or you create/add the credentials by clicking the `Add` button. **Use the `Test Connection` button** to verify your credentials are working correctly.

    ![image](https://github.com/johnttaylor/epc/assets/10332392/475bd597-dd66-4f3e-8ae2-43ef1f765776)

## Email Notification
1. Configure email notification for build failures (also includes an email when the build transitions to from failed to success).
   * **Note about gmail.** Gmail can be used as the SMTP server if you have valid gmail account.  The **_tricky_** bit is if/when you have 2FA enabled for the gmail account. In this scenario you need to create an [_app-key_](https://myaccount.google.com/apppasswords).  The created _app-key_ text is used as the password when configuring the smtp server.
   * Use the `Test configuration...` checkbox to verify the SMTP configuration.

   ![image](https://github.com/johnttaylor/epc/assets/10332392/8d963331-42b9-4a39-b543-f8f955ba4ced)

# Tool Configuration
1. Select `Dashboard->Manage Jenkins->Tools`
   
   ![image](https://github.com/johnttaylor/epc/assets/10332392/62e2c032-8967-473a-9f4f-d9a70143ed68)

## Git Installation
1. Builds are done on both Windows and Linux host machine.  The `git` command/path needs to define such that it will work on both hosts, i.e. **no** `.exe` file extension

  ![image](https://github.com/johnttaylor/epc/assets/10332392/c34ae70c-70fe-4aef-a0a0-3d209ea80073)
