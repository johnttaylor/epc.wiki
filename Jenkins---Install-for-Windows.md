Install instructions for [Jenkins](https://www.jenkins.io/) on a Windows machine. The most update instruction for installing Jenkins can be found [here](https://www.jenkins.io/doc/book/installing/).  The instructions are comprehensive and should get you up and running on Windows or other Operating systems.  The steps below is what I followed to install Jenkins on the build VM server. Before installing Jenkins and I had previous installed the [VIM Editor](https://www.vim.org/download.php#pc) and the [Git tools](https://git-scm.com/downloads).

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











