<h3>Table of Contents</h3>

- [Setting Up and Using Android Studio](#setting-up-and-using-android-studio)
  - [Step 0: Install Git](#step-0-install-git)
  - [Step 1: Downloading Android Studio](#step-1-downloading-android-studio)
  - [Step 2: Running the installer](#step-2-running-the-installer)
  - [Step 3: Installing the base Android Studio](#step-3-installing-the-base-android-studio)
  - [Step 4: Opening Android Studio and starting the Setup Wizard](#step-4-opening-android-studio-and-starting-the-setup-wizard)
  - [Step 5: Installing other components (SDK, emulator, etc.)](#step-5-installing-other-components-sdk-emulator-etc)
  - [Step 6: Cloning the MATES Github repository](#step-6-cloning-the-mates-github-repository)
  - [Step 7: Waiting for project setup](#step-7-waiting-for-project-setup)
  - [Finish](#finish)

### Setting Up and Using Android Studio
> [!NOTE]
> Installation instructions and pictures are in Windows, which will be different on macOS and Linux. However, the Android Studio UI is almost exactly the same on all three platforms.  
> For **macOS** users, follow Steps 0 and 1 and open the DMG file you downloaded. Then, drag the Android Studio app into your **Applications** folder. Then, go to [Step 4](#step-4-opening-android-studio-and-starting-the-setup-wizard).  
> For **Linux** users, follow the instructions highlighted [here](https://developer.android.com/studio/install#linux:~:text=To%20install%20Android%20Studio%20on%20Linux,from%20the%20Android%20Studio%20menu%20bar.), then come back to [Step 4](#step-4-opening-android-studio-and-starting-the-setup-wizard) when you get to the Setup Wizard.

> [!IMPORTANT]
> Skip to [Step 4](#step-4-opening-android-studio-and-starting-the-setup-wizard) if you are installing from a school computer, as the initial setup has already been done and you do not have admin privileges.

#### Step 0: Install Git
Make sure to have Git installed onto your computer. School computers already have this installed. Go [here](https://git-scm.com/downloads) to download the latest version for your operating system.

#### Step 1: Downloading Android Studio
Go to [https://developer.android.com/studio](https://developer.android.com/studio). Click on the download button, accept their terms and conditions, and download the executable (~1.3 GB).

[[/android-studio/images/step1.png|Android Studio homepage]]

#### Step 2: Running the installer
Run the executable, which should have the format `android-studio-[YEAR].[VERSION]-windows.exe`. Click on **Yes** on the User Account Control (UAC) prompt to allow this executable to run as an administrator.

[[/android-studio/images/step2.png|Running the executable]]

#### Step 3: Installing the base Android Studio
Click on the **Next >** buttons to continue through the installation (the default options given are all fine). Then, click on **Install** to start the base Android Studio install.

[[/android-studio/images/step3.png|Installing the base Android Studio]]

#### Step 4: Opening Android Studio and starting the Setup Wizard
After you installed the base Android Studio or login into a computer with base Android Studio installed, search for and open the `Android Studio` app.

[[/android-studio/images/step4.png|Searching for Android Studio in the Windows menu]]

A small window titled **Help improve Android Studio** should appear. Click on **Don't send**.

[[/android-studio/images/step4i2.png|Usage statistics window]]

You should now see the **Android Studio Setup Wizard**. Click on the **Next** button.

[[/android-studio/images/step4i3.png|The Android Studio Setup Wizard]]

#### Step 5: Installing other components (SDK, emulator, etc.)
You should now see this screen:

[[/android-studio/images/step5.png|Install screen]]

Check the *Standard* installation and continue, which installs the Android SDK (software development kit) and the Android device emulator. Accept the license agreement and click on Next. The installation should start. It may take a while to install everything.  

[[/android-studio/images/step5i2.png|Starting the installation]]

> [!IMPORTANT]
> **If you are installing on a school computer, or where you do not have admin privileges**, when the UAC prompt pops up, click on **No**. This will stop the installation of some components but is not a problem for our use case.  
> An error may also show, but clicking on **Next** or **Finish** should bypass that error.

#### Step 6: Cloning the MATES Github repository
After the installation, you should see this welcome screen:

[[/android-studio/images/step6.png|Welcome to Android Studio screen]]

Now, click on **Clone Repository** and paste the repository URL (as of writing this in the 2025-2026 season, it is `https://github.com/mates-robotics/Competition-Code-2025-2026`), then click on **Clone**.

[[/android-studio/images/step6i2.png|Cloning the repository]]

#### Step 7: Waiting for project setup
If you have done everything correct, you should see the initial project window:

[[/android-studio/images/step7.png|Project window]]

Give it some time to download the necessary libraries and other files and import the project (about 3-5 minutes).

> [!TIP]
> If you are getting a notification in the bottom right corner about **Microsoft Defender may affect IDE** and you are on your home computer, click on **Exclude folders** and accept the UAC prompt. Doing this can improve the IDE performance drastically. However, if you see this on a computer with no admin privileges (like a school computer) you will not be able to set this.

You will know once everything is imported when you see this folder structure on the left-hand side (with just `FtcRobotController` and `TeamCode`):

[[/android-studio/images/step7i2.png|Folder structure once everything is done]]

#### Finish
Nice! You have just installed Android Studio and downloaded the project. You can now continue to [Using Android Studio]().