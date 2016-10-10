## Setting up your OS

The OS that currently works without any problems or further changes is **[Ubuntu 14.04.1 LTS 64-bit](http://old-releases.ubuntu.com/releases/trusty/ubuntu-14.04.1-desktop-amd64.iso)** (the long-term release one). Use anything else at your own risk!

Note: [14.04.2 LTS](http://old-releases.ubuntu.com/releases/trusty/ubuntu-14.04.2-desktop-amd64.iso) works, 14.04.03 makes offnao segfault, and 14.04.04 has this issue.

You can run the OS natively on its own partition, or in a VM, it is recommended to have at least a 30Gb partition.
On Windows, good VM's are VMWare (which CSE students get for [free](http://taggi.cse.unsw.edu.au/FAQ/VMware_Academic_Program/)) and VirtualBox.

### Initial packages
If you are installing a brand new machine, then you should need to install:
* git

Additionally, you may find the following packages useful:
* gitk
* vim
* vim-gnome

Finally, it is worth cleaning up space by removing these packages you might not need:
* LibreOffice

Quick commands:

    sudo apt-get install git gitk vim vim-gnome
    sudo apt-get purge libreoffice*
    sudo apt-get autoremove

**Warning:** DO NOT run `sudo apt-get upgrade/update`. This will change the Ubuntu version beyond 14.04.01/02.


## Setting up a github account
 * Create yourself a github account: https://github.com/signup/free
 * Install your ssh public key into your github account at https://github.com/account/ssh.

    Note: If you don't have one you can make one by running: "ssh-keygen -t rsa" (without ") The key will be placed in ~/.ssh/id_rsa.pub
 * Set up your git settings to correspond to your github account

    git config --global user.name "Firstname Lastname"

    git config --global user.email "your_email@youremail.com"

While you're here, please remember to [add two-factor authentication (2FA) to your GitHub Account](https://help.github.com/articles/securing-your-account-with-two-factor-authentication-2fa/) if you haven't already.

Good 2FA phone apps include [Google Authenticator](https://support.google.com/accounts/answer/1066447?hl=en) and [Authy](https://www.authy.com/).

## Setting up the build environment

Before you begin you need to have a few dependencies installed namely: cmake and developer versions of zlib & glib. Try:

    # Should have CMake 2.8.12.2, earlier versions tend to have other issues
    sudo apt-get install cmake zlib1g-dev libglib2.0-dev

    # Extra libraries for 64 bit.
    sudo apt-get install libc6-i386 lib32z1-dev libstdc++6:i386 libbz2-1.0:i386 libfreetype6:i386 libglib2.0-0:i386 libsm6:i386 libxrandr2:i386 libfontconfig1:i386

Get our repository and run the build script by copy and pasting the following:

    git clone git@github.com:UNSWComputing/rUNSWift-2016-release.git rUNSWift
    cd rUNSWift
    bin/build_setup.sh

**NOTE: You will probably need a CSE login, or some other way to get the `LINUX_CTC_ZIP` file originally from Aldebaran into your rUNSWift/ctc directory.**

This will:
 * Set up your .bashrc with some robocup environment variables.
 * Add your ssh key to the image on the robots.
 * Download the cross toolchain (CTC) and generate some Makefiles.
 * Do an initial release and debug build.

This can take a long time, maybe half an hour, so now is a good time to go do something else.

Once this is finished, **close all open terminals**. The build setup creates some environment variables, which need to be loaded before you can run any of the runswift code (such as offnao).


## Setting up an Eclipse IDE Project
You can edit the code from Eclipse CDT. The benefit is it is easier to navigate around the code and you get pre-compiled error warnings as you write the code. The steps are:
 * Download and install Eclipse CDT [here](http://www.eclipse.org/downloads/download.php?file=/technology/epp/downloads/release/kepler/SR2/eclipse-cpp-kepler-SR2-linux-gtk-x86_64.tar.gz).
  * Altneratively, Eclipse CDT can be installed through apt using the package _eclipse-cdt_
 * Run eclipse CDT.
 * Choose File - Import - C/C++ Existing Code as Makefile Project - Select Linux GCC as Toolchain - Choose the runswift code project path
 * Done!

## Alternatives (CLion and Sublime)

If you are having trouble with Eclipse due to not having enough RAM/getting errors about not having enough Heap space, there are alternatives.
* CLion is free for university students if you sign up for a free [JetBrains](https://www.jetbrains.com/student/) account.
* [Atom](https://atom.io/) is particularly hackable, e.g. install it then type ``atom .`` in any folder 👍
* Sublime is also another great free text editor you can check out.

## Final Steps

If you have followed the above steps without any issues then go you should be able to run offnao:

    ~/runswift/build-release/utils/offnao/offnao

## Syncing with the robot

You may find [[Networking and Passwords]] useful here.

Make sure the robot you are syncing with has been set up - check [[Robot Statuses]]. If the robot has not been set up, [flash the robot](https://github.com/UNSWComputing/rUNSWift-2016-release/wiki/Flashing). If you are syncing with Tank:

    nao_sync <args> tank

or

    nao_sync <args> -b build-relwithdebinfo tank

The first is for normal execution, the second is if you want debugging symbols (it will sync from the build-relwithdebinfo directory instead, so make sure you run 'make' there instead of in your build-release directory). You should learn more about the other nao_sync flags with `nao_sync --help`. Typically, you will run `nao_sync -rad tank` to sync runswift and remove old files.

## Running the code

You can either:
* ssh into the robot with `ssh nao@tank.local` and run the 'runswift' command, or
* Load runswift by triple tapping the robot's chest or sliding your finger across the touch panels on it's head from front(eyes) to back(fan)

Either way, after doing this you will need to double tap the chest to make it stiffen its body, and then toggle to penalized/playing modes with single taps of the chest.

There is more information on the button press interface and indicator lights at [[Button Presses For Nao]].

## Summary

So basically, from now on your build process will be something like:
 1. \<Make changes to code\>
 1. cd build-release; make;
 1. nao_sync -rad tank
 1. Launch the robot through button presses
 1. (Depending on what you're doing) Connect to the robot via [[Offnao]] and track its progress
