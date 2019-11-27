Platform specific build instructions for libDaisy/DaisySP on Linux, Mac, and Windows.

# Platforms
- [Linux](#linux)

- [Mac](#mac)

- [Windows](#windows)

# Linux

## 1. Get the Source
Clone the [Daisy repository](https://github.com/electro-smith/libdaisy) from Github using a terminal application, Github GUI client, or by downloading a .zip file from Github.com. 

### Option 1: Cloning With a Terminal Application
If you are using a terminal, make sure that git is installed, navigate to the directory where you want the repository to be downloaded, and paste the following into your command prompt:

```
git clone https://github.com/electro-smith/libdaisy
```

If you do not already have git installed, see [these instructions.](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)

### Option 2: Cloning With a Github GUI Client
There are many available Github GUI clients for Linux. Here are some of the most commonly used. See instructions for cloning a repository in your specific application. 

- [GitKraken](https://www.gitkraken.com/)

- [Git Cola](https://git-cola.github.io/)

- [SmartGit](https://www.tecmint.com/best-gui-git-clients-git-repository-viewers-for-linux/)

### Option 3: Downloading the Repository as .ZIP File

In the code tab of the libDaisy repository, you will see a green button in the top right corner labeled "clone or download".

Click on the button and the "Download ZIP" option will appear:

![](https://github.com/andrewikenberry/ES_libdaisy/blob/master/resources/download_repo_screenshot.PNG)

## 2. Install the Dependencies

### Make
On most Linux systems make is installed by default. However, if it is not already on your machine, here are instructions for installing on Debian/Ubuntu.

In a terminal application paste the following into your command prompt:

```
sudo apt-get install build-essential
```

### Toolchain
Download and install the [GNU Embedded Toolchain for Arm.](https://developer.arm.com/tools-and-software/open-source-software/developer-tools/gnu-toolchain/gnu-rm/downloads)

## 3. Build the Project
In the root directory there is a script that will build libDaisy, DaisySP, and all examples. 

To run this script, navigate to the Daisy repository in a terminal application (This is an example path, yours may be different):

```
cd ~/Desktop/libdaisy
```

Now, run the following:

```
./rebuild_all.sh
```

That's it! 
You should now have a fully functioning Daisy build environment. 

To build a specific example, navigate to the example's folder:

```
cd ~/desktop/libdaisy/example_projects/patch_vco/
```

And then type the following:

```
make
```

## Troubleshooting
If your build was not successful, here are the most common reasons why:

# Mac

## 1. Get the Source
Clone the [Daisy repository](https://github.com/electro-smith/libdaisy) from Github using the Terminal application, a Github GUI client, or by downloading a .zip file from Github.com. 

### Option 1: Cloning With Terminal
If you are using Terminal, make sure that git is installed, navigate to the directory where you want the repository to be downloaded, and paste the following into your command prompt:

```
git clone https://github.com/electro-smith/libdaisy
```

If you do not already have git installed, see [these instructions.](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)


### Option 2: Cloning With a Github GUI Client
There are many available Github GUI clients for Mac. Here are some of the most commonly used. See instructions for cloning a repository in your specific application. 

- [Fork](https://git-fork.com/)

- [Github Desktop](https://desktop.github.com/)

- [Sourcetree](https://www.sourcetreeapp.com/)

### Option 3: Downloading the Repository as .ZIP File

In the code tab of the libDaisy repository, you will see a green button in the top right corner labeled "clone or download".

Click on the button and the "Download ZIP" option will appear:

![](https://github.com/andrewikenberry/ES_libdaisy/blob/master/resources/download_repo_screenshot.PNG)

## 2. Install the Dependencies

### Make
If you have Xcode installed, there is a chance that Make already exists on your system. You can test this by opening Terminal and typing `make`.
If it is not installed already, you can download the command line tools package(which includes Make), or use Homebrew to install it.
Follow the links below for your choice of installation. 

Option 1 - [Command Line Tools](http://osxdaily.com/2014/02/12/install-command-line-tools-mac-os-x/)

Option 2 - [Homebrew](https://brew.sh/)

### Toolchain
Download and install the [GNU Embedded Toolchain for Arm.](https://developer.arm.com/tools-and-software/open-source-software/developer-tools/gnu-toolchain/gnu-rm/downloads)

## 3. Build the Project
In the root directory there is a script that will build libDaisy, DaisySP, and all examples. 

To run this script, navigate to the Daisy repository in Terminal (This is an example path, yours may be different):

```
cd ~/Desktop/libdaisy
```

Now, run the following:

```
./rebuild_all.sh
```

That's it! 
You should now have a fully functioning Daisy build environment. 

To build a specific example, navigate to the example's folder:

```
cd ~/desktop/libdaisy/example_projects/patch_vco/
```

And then type the following:

```
make
```

## Troubleshooting
If your build was not successful, here are the most common reasons why:

# Windows

## 1. Get the Source
Clone the [Daisy repository](https://github.com/electro-smith/libdaisy) from Github using a terminal application, a Github GUI client, or by downloading a .zip file from Github.com. 

### Option 1: Cloning With a Terminal Application
If you are using a terminal, make sure that git is installed, navigate to the directory where you want the repository to be downloaded, and paste the following into your command prompt:

```
git clone https://github.com/electro-smith/libdaisy
```

If you do not already have git installed, see [these instructions.](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)

If you do not already have a terminal application installed, [Git Bash](https://gitforwindows.org/) is a good option.


### Option 2: Cloning With a Github GUI Client
There are many available Github GUI clients for Windows. Here are some of the most commonly used. See instructions for cloning a repository in your specific application. 

- [Github Desktop](https://desktop.github.com/)

- [GitKraken](https://www.gitkraken.com/)

- [Sourcetree](https://www.sourcetreeapp.com/)

### Option 3: Downloading the Repository as .ZIP File

In the code tab of the libDaisy repository, you will see a green button in the top right corner labeled "clone or download".

Click on the button and the "Download ZIP" option will appear:

![](https://github.com/andrewikenberry/ES_libdaisy/blob/master/resources/download_repo_screenshot.PNG)

## 2. Install the Dependencies

### Make
Make is included in the [GNUWin32](http://gnuwin32.sourceforge.net/packages/make.htm) package of tools. Download the Setup program for an installer. 

Once this is installed, you will need to [add the path to your environment variables.](https://helpdeskgeek.com/windows-10/add-windows-path-environment-variable/)

### Toolchain
Download and install the [GNU Embedded Toolchain for Arm.](https://developer.arm.com/tools-and-software/open-source-software/developer-tools/gnu-toolchain/gnu-rm/downloads)

Once this is installed, you will need to [add the path to your environment variables.](https://helpdeskgeek.com/windows-10/add-windows-path-environment-variable/)

## 3. Build the Project
In the root directory there is a script that will build libDaisy, DaisySP, and all examples. 

To run this script, navigate to the Daisy repository in Terminal (This is an example path, yours may be different):

```
cd ~/Desktop/libdaisy
```

Now, run the following:

```
./rebuild_all.sh
```

That's it! 
You should now have a fully functioning Daisy build environment. 

To build a specific example, navigate to the example's folder:

```
cd ~/desktop/libdaisy/example_projects/patch_vco/
```

And then type the following:

```
make
```

## Troubleshooting
If your build was not successful, here are the most common reasons why: