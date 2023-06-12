# Create a Personal Access Token (PAT) in GitHub
1. Login into the GitHub account
2. Go to `Settings` under the account
3. Select `Developer Settings`

   ![image](https://github.com/johnttaylor/epc/assets/10332392/2d8a7056-fabc-4458-b734-c4d0fb8c2095)

4. Select `Token (classic)`

   ![image](https://github.com/johnttaylor/epc/assets/10332392/b2d8fdaf-f8c0-4d98-b8cc-e4702debd7d5)

5. Select `Generate new token->Generate new token (classic)`

   ![image](https://github.com/johnttaylor/epc/assets/10332392/dad5b818-8702-48d5-aee1-d768b37a3f16)

6. Create the token. You will be required to select an expiration time for the new PAT.  For the Jenkins Server - `no-expiration` was selected.  Review the list to below to for what scope the PAT needs.  The bolded items are the scope selections for the Jenkins server.

   * **`admin:repo_hook`** - For managing hooks at GitHub Repositories level including for [Multibranch Pipeline](https://plugins.jenkins.io/workflow-multibranch)
   * `admin:org_hook` - For managing hooks at GitHub Organizations level for [GitHub Organization Folders](https://plugins.jenkins.io/github-organization-folder)
   * **`repo`** - to see private repos. Please note that this is a parent scope, allowing full control of private repositories that includes:
   * `repo:status` - to manipulate commit statuses
   * `repo:﻿repo_deployment` - to manipulate deployment statuses
   * `repo:﻿﻿public_repo` - to access to public repositories
   * `read:org` and `user:email` - recommended minimum for [GitHub Authentication plugin](https://plugins.jenkins.io/github-oauth/) scopes.The following scope is required for Jenkins:

   ![image](https://github.com/johnttaylor/epc/assets/10332392/089fce0a-204f-4021-89fc-c956f29c645d)

