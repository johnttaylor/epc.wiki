Install instructions for [Jenkins](https://www.jenkins.io/) on a Windows machine. The most update instruction for installing Jenkins can be found [here](https://www.jenkins.io/doc/book/installing/).  The instructions on the Jenkins page are comprehensive and should get you up and running on Windows or other Operating systems.  The steps below is what I followed to install Jenkins on the build VM server. Before installing Jenkins and I had previous installed the [VIM Editor](https://www.vim.org/download.php#pc) and the [Git tools](https://git-scm.com/downloads).

### JAVA
* Install JAVA 17.0.6 by downloading and running the [Windows installer](https://www.oracle.com/java/technologies/javase/jdk17-archive-downloads.html).  
   * Accept the default install options when running the installer.

### Download Jenkins installer
* Download the [Windows installer](https://www.jenkins.io/download/#downloading-jenkins) for Jenkins 2.401.1 LTS and then run the Windows Installer to launch the the Installation Setup Wizard. **NOTE** Jenkins will be installed as a Window Service.

### Installation Setup Wizard
The steps below are copied from the Jenkins web site. Visit the Jenkins [web site](https://www.jenkins.io/doc/book/installing/) for latest up to date steps.
1. **Setup Wizard**
   * On opening the Windows Installer, an Installation Setup Wizard appears, Click Next on the Setup Wizard to start your installation

     <img src="https://github.com/johnttaylor/epc/assets/10332392/e6f3d0ce-a028-481e-9162-6cae467de6f1" width=50% height=50%>

2. **Select destination folder**
   * Select the destination folder to store your Jenkins Installation and click Next to continue.
     * Note: For the GM6000 VM, the destination directory was set to `C:\Jenkins`

       <img src="https://github.com/johnttaylor/epc/assets/10332392/d8ea4470-222e-4291-847f-3575bad196f7" width=50% height=50%>

3. **Service login credentials**
   * When Installing Jenkins, it is recommended to install and run Jenkins as an independent windows service using a local or domain user as it is much safer than running Jenkins using Local System (Windows equivalent of root) which will grant Jenkins full access to your machine and services.
   * To run Jenkins service using a local or domain user, specify the domain user name and password with which you want to run Jenkins, click on Test Credentials to test your domain credentials and click on Next.

     <img src="https://github.com/johnttaylor/epc/assets/10332392/cce2ba05-436a-49b6-83e9-2d15ad0b8a63" width=50% height=50%>

1. **Port selection**
   * Specify the port on which Jenkins will be running, Test Port button to validate whether the specified port if free on your machine or not. Consequently, if the port is free, it will show a green tick mark as shown below, then click on Next.

     <img src="https://github.com/johnttaylor/epc/assets/10332392/90b0f7f7-fb0c-47fc-8e8b-f433d759b4a4 " width=50% height=50%>

1. **Select Java home directory**
   * The installation process checks for Java on your machine and prefills the dialog with the Java home directory. If the needed Java version is not installed on your machine, you will be prompted to install it. Once your Java home directory has been selected, click on Next to continue.
     
     <img src="https://github.com/johnttaylor/epc/assets/10332392/398905ef-8f63-4f78-98b3-57f25012f192" width=50% height=50%>
 
1. **Custom setup**
   * Select other services that need to be installed with Jenkins and click on Next.

     <img src="https://github.com/johnttaylor/epc/assets/10332392/d9ccd726-78ca-43b5-b1ca-f83ed7d88ded" width=50% height=50%>

1. **Install Jenkins**
   * Click on the Install button to start the installation of Jenkins.
   
     <img src="https://github.com/johnttaylor/epc/assets/10332392/e9a68ef9-154a-46f6-ab26-7121c18e599c" width=50% height=50%>

    * Additionally, clicking on the Install button will show the progress bar of installation, as shown below.

      <img src="https://github.com/johnttaylor/epc/assets/10332392/6ea49601-189f-46fb-875c-8096bc525ace" width=50% height=50%>

1. **Finish Jenkins installation**
   * Once the installation completes, click on Finish to complete the installation. Jenkins will be installed as a Windows Service. You can validate this by browsing the services section, as shown below.

     <img src="https://github.com/johnttaylor/epc/assets/10332392/63a06349-c2f1-469b-ba28-d834cb14a5fd" width=50% height=50%>

### Post-installation setup Wizard
After downloading, installing and running Jenkins, the post-installation setup wizard begins.
This setup wizard takes you through a few quick "one-off" steps to unlock Jenkins, customize it with plugins and create the first administrator user through which you can continue accessing Jenkins.

#### Unlocking Jenkins
When you first access a new Jenkins instance, you are asked to unlock it using an automatically-generated password.

1. Browse to http://localhost:8080 (or whichever port you configured for Jenkins when installing it) and wait until the Unlock Jenkins page appears.
   
   <img src="https://github.com/johnttaylor/epc/assets/10332392/5a0b630f-24b0-4304-9891-889b761510e9" width=50% height=50%>

2. The initial Administrator password should be found under the Jenkins installation path (set at Step 2 in Jenkins Installation). For default installation location to `C:\Program Files\Jenkins`, a file called `initialAdminPassword` can be found under `C:\Program Files\Jenkins\secrets`. However, If a custom path for Jenkins installation was selected, then you should check that location for `initialAdminPassword` file.

   <img src="https://github.com/johnttaylor/epc/assets/10332392/e6c744c3-9d16-4146-93d0-fa4e175a34a3" width=50% height=50%>

3. Open the highlighted file and copy the content of the `initialAdminPassword` file.

   <img src="https://github.com/johnttaylor/epc/assets/10332392/74942317-dfd9-4ea5-8050-9e2ce95f0a82" width=50% height=50%>

4. On the Unlock Jenkins page, paste this password into the Administrator password field and click Continue.
   * You can also access Jenkins logs in the jenkins.err.log file in your Jenkins directory specified during the installation.
   * The Jenkins log file is another location (in the Jenkins home directory) where the initial password can also be obtained.

      <img src="https://github.com/johnttaylor/epc/assets/10332392/b67cd82a-2fda-4996-86cd-53b76defd12d" width=50% height=50%>

   This password must be entered in the setup wizard on new Jenkins installations before you can access Jenkins’s main UI. This password also serves as the default administrator account’s password (with username "admin") if you happen to skip the subsequent user-creation step in the setup wizard.

#### Customizing Jenkins with plugins
After unlocking Jenkins, the Customize Jenkins page appears. Here you can install any number of useful plugins as part of your initial setup. Click one of the two options shown:
  * Install suggested plugins - to install the recommended set of plugins, which are based on most common use cases.
  * Select plugins to install - to choose which set of plugins to initially install. When you first access the plugin selection page, the suggested plugins are selected by default.

**NOTES:** 
* If you are not sure what plugins you need, choose Install suggested plugins. You can install (or remove) additional Jenkins plugins at a later point in time via the Manage Jenkins > Plugins page in Jenkins.
* On my install I selected _recommended set of plugins_  and **many** of the plugins failed to install.  That is okay, because any needed plugins can be installed later.

#### Creating the first administrator user
Finally, after customizing Jenkins with plugins, Jenkins asks you to create your first administrator user.
1. When the Create First Admin User page appears, specify the details for your administrator user in the respective fields and click Save and Finish.
2. When the Jenkins is ready page appears, click Start using Jenkins.
   * This page may indicate Jenkins is almost ready! instead and if so, click Restart.
   * If the page does not automatically refresh after a minute, use your web browser to refresh the page manually.
3. If required, log in to Jenkins with the credentials of the user you just created and you are ready to start using Jenkins!




















