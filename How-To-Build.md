Platform specific build instructions for libDaisy/DaisySP on Linux, Mac, or Windows.

# Platforms
- [Linux](##linux)

- [Mac](##mac)

- [Windows](##windows)

# Linux

## 1. Get the Source
Clone the [Daisy repository](https://github.com/electro-smith/libdaisy) from Github using a terminal application, Github GUI client, or by downloading a .zip file from Github.com. 

### Cloning With Terminal
If you are using a terminal, make sure that git is installed, navigate to the directory where you want the repository to be downloaded, and paste the following into your command prompt:

```
git clone https://github.com/electro-smith/libdaisy
```

### Cloning With Github GUI Client
There are many Github GUI clients. Here are some of the most commonly used. See instructions for cloning a repository in your specific application. 

- [GitKraken](https://www.gitkraken.com/)

- [Git Cola](https://git-cola.github.io/)

- [SmartGit](https://www.tecmint.com/best-gui-git-clients-git-repository-viewers-for-linux/)

### Downloading Repository as .ZIP File

In the code tab of the libDaisy repository, you will see a green button in the top right corner labeled "clone or download".
Click on the button and the "Download ZIP" option will appear. 

INSERT SCREENSHOT HERE

## 2. Install the Dependencies

### Make
On most Linux systems make is installed by default. However, if it is not already on your machine, here are instructions for installing on Debian/Ubuntu.
In a terminal application paste the following into your command prompt.

```
sudo apt-get install build-essential
```

### Toolchain
Download and install the [GNU Embedded Toolchain for Arm.](https://developer.arm.com/tools-and-software/open-source-software/developer-tools/gnu-toolchain/gnu-rm/downloads)

## 3. Build the Project
In the root directory there is a script that will build libDaisy, DaisySP, and all examples. 

To run this script, navigate to the repository in a terminal application (This is an example path. Yours may be different):
```
cd ~/Desktop/libdaisy
```

Now, run the following:
```
./rebuild all
```

That's it! 
You should now have a fully functioning Daisy build environment. 

## Troubleshooting
If your build was not successful, here are the most common reasons why:

### Make not installed (replace with what the actual error message would say)
blah blah blah 

### Toolchain not installed (replace with what the actual error message would say)
blah blah blah 

#### 


# Mac

# Windows


# Requirements (All platforms) 

- make - Follow [these instructions](http://gnuwin32.sourceforge.net/packages/make.htm) for installing on Windows. Otherwise you'll either already have it, or can get it through a package manager.

- [arm-none-eabi toolchain](https://developer.arm.com/tools-and-software/open-source-software/developer-tools/gnu-toolchain/gnu-rm/downloads) - GNU Embedded compiler tools -- currently using Version 8-2019-q3-update.

# Instructions

To build any of the examples, navigate to their folder:

```
cd examples/oscillator
```

and use make to build.

```
make
```