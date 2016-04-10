# Getting Started

## Setting up the environment

### Installing Android Studio and SDK Tools

Before installing Android Studio and SDK Tools, you need to check the version of the JDK (Java Development Kit) installed on your machine. You can check the version by typing `javac -version` in the command line. If the JDK is not available or the version is lower than 1.8, download the [Java SE Development Kit 8](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) and install it.

Once the JDK installs, you should add the new system variable `JAVA_HOME` that points to your JDK folder, for example `C:\Program Files\Java\jdk1.8.0_77`.

Now you are ready to download and start installing the Android Studio. The installation is a simple wizard which installs the IDE and SDK tools at the same time, together with `Android Virtual Device` which is a "preconfigured and optimized Android Virtual Device for app testing on the emulator". The default `Android SDK` installation location is `C:\Users\smuko\AppData\Local\Android\sdk`, while `Android Studio` installs in `C:\Program Files\Android\Android Studio`, however, once the Android Studio installs it will prompt you to install the SDK, which than alerts you that your path shouldn't have white spaces, so you should change it to something like `C:\Android\android-sdk`. 

During the installation of SDK components via Android Studio, I got the following error **Unable to create a virtual device: Missing system image required for an AVD setup**.


## Creating a Hello World Project

### Deciding which version to use