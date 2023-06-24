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
     * `read:org` and `user:email` - recommended minimum for [GitHub Authentication plugin](https://plugins.jenkins.io/github-oauth/) scopes. 

   ![image](https://github.com/johnttaylor/epc/assets/10332392/089fce0a-204f-4021-89fc-c956f29c645d)

# Create Jenkins Credential for the PAT Token
1. Select `Manage Jenkins`

   <img src="https://github.com/johnttaylor/epc/assets/10332392/134e8b97-9f3f-4c3c-b161-99ae92d753cb" width=75% height=75%>

2. Select `Credentials`

   <img src="https://github.com/johnttaylor/epc/assets/10332392/9c69078e-8fbd-4659-9e8d-42476f0911dd" width=75% height=75%>

3. Click `System` 

   <img src="https://github.com/johnttaylor/epc/assets/10332392/e53e1db3-f6bc-4a5d-aad0-6ce71052a141" width=75% height=75%>

4. Click `Global credentials (unrestricted)`  

   <img src="https://github.com/johnttaylor/epc/assets/10332392/78f9a011-7a3b-4b54-9d51-994c3499bb55" width=75% height=75%>

5. Click `Add Credentials`

   <img src="https://github.com/johnttaylor/epc/assets/10332392/fd533b17-1a36-48ea-ae69-5791a804f72f" width=75% height=75%>

6. Select `Secret Text`, provide a `Description`, enter the PAT Token into the `Secret` field, and then press the `Create` button

   <img src="https://github.com/johnttaylor/epc/assets/10332392/693cd01a-f734-4968-9f1c-5a582f7a0ea5"  width=75% height=50%>

