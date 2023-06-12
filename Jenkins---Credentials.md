There are two sets of credentials needed for Jenkins to access/interface with GitHub.
1. Credentials to access the repositories
1. Credentials to interface with GitHub's Hook/REST APIs

## Repository credentials
The Jenkins server is setup to use SSH Keys for accessing the repositories.  This involves the following steps
1. Creating a SSH Key
2. Adding the public key to GitHub
3. Adding the private key to Jenkins

### Creating a SSH Key on a Windows host
1. Open a power-shell window and type the following:
   ```
   PS C:\Users\johnt> ssh-keygen -t ed25519 -C "your_email@example.com"
   ````
   * This will create a `.ssh` sub-directory containing the new SSH key
     ```
     PS C:\Users\johnt> dir .ssh


         Directory: C:\Users\johnt\.ssh


     Mode                 LastWriteTime         Length Name
     ----                 -------------         ------ ----
     -a----          6/4/2023   6:18 PM            419 id_ed25519
     -a----          6/4/2023   6:18 PM            106 id_ed25519.pub
     -a----          6/4/2023   6:20 PM            828 known_hosts     
     -a----          6/4/2023   6:20 PM             92 known_hosts.old
     ```
     * The `id_ed25519` file is the private key. And the the `id_ed25519.pub` is the public key.  Both of these files are text files.

### Update GitHub with the public key
1. Login into the GitHub account
2. Go to `Settings` under the account
3. Select `SSH and GPG Keys`

   <img src="https://github.com/johnttaylor/epc/assets/10332392/5fbe1d02-7c1f-4809-8824-bd2ee3b594d5" width=50% height=50%>

4. Select `New SSH Key`

   <img src="https://github.com/johnttaylor/epc/assets/10332392/d8d35f53-5ad2-44a1-95c7-36f03cee79d1" width=100% height=100%>

5. Fill in the `Title` field, set `Key type` field to `Authentication Key`, and copy the contents of the public key file into the `Key` Window, and click the `Add SSH Key` button.

   <img src="https://github.com/johnttaylor/epc/assets/10332392/8bf12efb-d148-4a3c-bca7-67a2ef7e2be8" width=100% height=100%>

### Update Jenkins with Priv
