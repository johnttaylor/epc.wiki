The code base supports compiling the platform independent code for a Linux target.  Our Jenkins installation (aka the master Jenkins controller) is a Windows box.  For supporting Linux builds there are two options:
1. Setup an Linux PC/VM as a Jenkins slave build agent
1. Install WSL on the Windows build machine and have the 'build all script' invoke a WSL session to perform the Linux builds.
   * This is the preferred option because is simplifies the Jenkins build jobs - **HOWEVER** there is a [bug](https://github.com/microsoft/WSL/issues/9231) in WSL that prevents it from being called from a Windows Service (and our build machine is Windows 11 and the suggested work-around do not work  :( ).

## Linux Agent
One option for a Linux based slave build agent - is to have Jenkins simply SSH into the Linux box.  This requires:
1. Linux box (or VM)
1. The GCC compiler toolchain installed on the Linux box
1. Python 3.x installed on the box **and** an alias setup for `python` so that it calls the `python3` executable
1. SSH Daemon running on the Linux box.
1. Create a _jenkins_ user account (can be any name - just needs to be dedicate user account for Jenkins)
1. Create a set of SSH keys for Jenkins to use when SSH'ing into the Linux box.
   1. On the Linux box, login as the _jenkins_ user
   1. In the _jenkins_ home directory, create a set of SSH keys by typing `ssh-keygen`
      * This will create a `.ssh` directory that contains two key files: `id_rsa` and `id_rsa.pub`
   1. In the `.ssh/` directory, copy the file `id_rsa.pub` to `authorized_keys`
      * **Make sure** that the permission bits are set corrrectly for the `.ssh/` directory and the contained `authorized_keys` file (i.e. if the permissions are wrong, the SSH connection will fail).  Type the following to set the correct permissions, where _jenkins_ is the user account:
        ```
        chown -R jenkins .ssh
        chmod 600 .ssh/authorized_keys
        chmod 700 .ssh
        ```
1. Add the private key (i.e. the `is_rsa` file contents) to Jenkins.  Follow the steps [here](https://github.com/johnttaylor/epc/wiki/Jenkins---SSH-Credentials#update-jenkins-with-the-private-key) to create a new SSH Credential for Jenkins.  Name the credentials (e.g. `Linux Build Agent`) so you can find it when configuring the Linux agent.

## Jenkins Agent Setup
1. Select `Dashboard->Manage Jenkins->Nodes and Clouds` and click `New Nodes`
   
   ![image](https://github.com/johnttaylor/epc/assets/10332392/9704f384-6891-4cc5-a310-76f86a6f93f3)

2. Fill in the following fields:
   * Set the _Name_ field
   * For the _Usage_ field, select `Only build jobs with label expressions matching this node`
   * For the _Launch Method_ field, select `Launch agents via SSH`
   * For the _Credentials_ field, select the SSH credential created when setting up the Linux machine


![image](https://github.com/johnttaylor/epc/assets/10332392/ba26ea1c-6db5-4e22-b3e8-3cca346c711a)




