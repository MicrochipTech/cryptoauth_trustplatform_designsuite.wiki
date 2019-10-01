This section provides steps to install Anaconda distributor manually. In this process its required to download the TrustPlatform DesignSuite from GitHub.

## 1. Anaconda python distribution
1.	Open [Anaconda Distribution](https://www.anaconda.com/distribution/) to download the Anaconda installer
2. Click the icon depending upon your Operating System. All the steps followed here are for windows but should be similar for other Operating Systems.

![](images/os_selection.png)

3. Anaconda has both the 32bit and 64bit installer for different platform. Download the latest python 3.x version for your platform.

![](images/python_selection.png)

4.	Once the installer is downloaded, double click it to start the setup Window as shown in below figure and click **Next**.

![](images/a3_setup.png)

5.	It will take you to the user agreement page, Click I Agree to proceed.

![](images/a3_license.png)

6.	Select the Installation type and the click Next.

![](images/a3_install_type.png)

7.	Select the User Home directory for the base path. Overwrite it to \Users\your_username\Trust_Platform if the tool is proposing a different path.

![](images/a3_install_location.png)

8.	Make sure both the check boxes are unchecked then click on Install.

![](images/a3_path.png)

9.	The below windows show the status of the installation and click Next Once the installation is complete.

![](images/a3_install_complete.png)

![](images/a3_pycharm.png)

10.	Uncheck both the check boxes and click Finish to complete the installation.

![](images/a3_complete.png)


## 2. Get the GitHub Content

### 2.1 Clone method:
   If you are used to clone GitHub repositories, clone the content of this GitHub repository while making sure to pull the referenced submodules with the following command or the equivalent in your preferred git client application."

      git clone --recursive -j8 https://github.com/MicrochipTech/cryptoauth_trustplatform_designsuite.git

   It will clone the content of this GitHub repository and also fetch 2 submodules:
   - [CryptoAuthLib](https://github.com/MicrochipTech/cryptoauthlib)
   - [MicroECC](https://github.com/kmackay/micro-ecc)

   **Move the content of the cloned repository to your home directory**

### 2.2 Download method:
   1. Download and Extract the Zip file content for [TrustPlatform Design Suite](https://github.com/MicrochipTech/cryptoauth_trustplatform_designsuite/archive/master.zip)  and **move it to your home directory**
   2. Repeat that step for the individual submodules
      - Download and Extract [CryptoAuthLib repository](https://github.com/MicrochipTech/cryptoauthlib/archive/af8187776cd3f3faf8bed412eaf6ff7221862e19.zip) and move its content into the `cryptoauth_trustplatform_designsuite\TFLXTLS_Use_Case\c\dependencies\cryptoauthlib\` folder
      - Download and Extract [MicroECC repository](https://github.com/kmackay/micro-ecc/archive/601bd11062c551b108adbb43ba99f199b840777c.zip) and move its content into the `cryptoauth_trustplatform_designsuite\TFLXTLS_Use_Case\c\dependencies\micro-ecc\` folder

         ![](images/clone_path.png)

Moving forward, whenever the tools request to start a Jupyter Notebook, start jupyter from cryptoauth_trustplatform_designsuite folder.

      jupyter notebook

This should pop-up Jupyter homescreen (localhost) with options to navigate folders and execute Notebooks.

