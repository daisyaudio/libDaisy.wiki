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

Homebrew is the recommended way to get started doing development on MacOS

Follow the instructions to install Homebrew on your Mac:
[Homebrew](https://brew.sh/)

### Toolchain

You will need to have the arm embedded toolchain:

```bash
brew install make armmbed/formulae/arm-none-eabi-gcc
```

## 3. Build the Project
In the root directory there is a script that will build libDaisy, DaisySP, and all examples. 

To run this script, navigate to the Daisy repository in Terminal (This is an example path, yours may be different):

```
cd ~/Desktop/libdaisy
```

If you're on a pre-catalina (10.15) version of MacOS You can now rebuild all.
```bash
./rebuild_all.sh
```

For MacOS Catalina  and later you will need to temporarily disable security checks on the ARM toolchain, once you have run the full toolchain you can re-enable the security checks.
```bash 
sudo spctl --master-disable
./rebuild_all.sh
sudo spctl —master-enable
```

The current release of OpenOCD 0.10 is missing the stm32h7x hardware profile

To use openocd you will need to build latest from a github mirror. 

See https://docs.espressif.com/projects/esp-idf/en/latest/api-guides/jtag-debugging/building-openocd-macos.html

Once you have built the openocd tool from master you can run ```make install```. Assuming you are running homebrew and have permissions to /usr/local

To test your OpenOCD install from the root of the libdaisy source tree:

    cd core
    make openocd

You should see something like the following

    Info : auto-selecting first available session transport "hla_swd". To override use 'transport select <transport>'.
    Info : The selected transport took over low-level target control. The results might differ compared to plain JTAG/SWD
    Info : Listening on port 6666 for tcl connections
    Info : Listening on port 4444 for telnet connections
    Info : clock speed 1800 kHz
    Info : STLINK V2J29S7 (API v2) VID:PID 0483:3748
    Info : Target voltage: 3.154331
    Info : stm32h7x.cpu: hardware has 8 breakpoints, 4 watchpoints
    Info : Listening on port 3333 for gdb connections


That's it! 
You should now have a fully functioning Daisy build environment. 

To build a specific example, navigate to the example's folder:

```
cd ~/desktop/libdaisy/hardware_platforms/patch/examples/patch_vco
```

You can now build and program your daisy!

```
make && make program
```

## Troubleshooting
If your build was not successful, here are the most common reasons why:

   - You are running MacOS Catalina and permissions are blocking the toolchain from running
   - You have the wrong version of openocd
   - You are running an example from the wrong hardware platform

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
