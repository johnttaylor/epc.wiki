To enforce the workflow of the CI builds must be be successful before merging a Pull Request, the following setup needs to be performed in GitHub.  The steps should be applied to **both** the `develop` and `main` branches.

# Enable Branch Rules
1. Go to the repository and select `Settings`

   ![image](https://github.com/johnttaylor/epc/assets/10332392/280ca86d-64a8-4764-9b99-e252fbdc1fa7)

2. Select 'Branches'

   ![image](https://github.com/johnttaylor/epc/assets/10332392/d8e9168f-d4a2-4efc-8f8f-3c0b825230ae)

3. For each branch, add a branch rule by selection `Add rule`

   ![image](https://github.com/johnttaylor/epc/assets/10332392/6733815c-83f3-4a36-af08-90b7e9426032)

4. Enter the branch name and select the `Require status checks to pass before merging` and `Require branches to be up to date before merging` options, then click the `Create` button at the bottom of the page.

   ![image](https://github.com/johnttaylor/epc/assets/10332392/3ef893cd-0207-420f-a06f-f76b668489e8)

