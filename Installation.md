# Installation

First of all, understand that the way to install Qpdf Tools depends on your Linux distribution.

If you use Ubuntu, Debian, Linux Mint or another Debian-based distribution (that uses dpkg as a package manager) see the "[Debian package
](#Debian-package)" section.

If you use Arch Linux or any other distribution that supports AUR (like Manjaro), go to the "[AUR](#AUR)" section

If your Linux distribution is none of these, there is a possibility of "[Installing from source](#Installing-from-source)". But only follow this tutorial if you know what you are doing. Be careful.

Building packages and maintaining them is a hard task, we currently do not have the resources to generate packages for other distributions. Much less to port Qpdf Tools for Windows or macOS. If you want to see how to help and make this possible, check the Wiki's "[Contributing](https://github.com/silash35/qpdftools/wiki/Contributing)" page.

## Debian package

It is simple to install Qpdf Tools on Debian-based distributions. Just add run these commands in the terminal:

    sudo add-apt-repository ppa:silash35/qpdftools

    sudo apt-get update

    sudo apt install qpdftools

If for some reason the installation does not work, first open an issue, then manually install the latest .deb package available for download at [this link](https://github.com/silash35/qpdftools/releases)

## AUR

If your distribution supports AUR, just look for the "qpdftools" package and install it.

## Installing from source

Installation from source is not recommended for normal users. Do this only if you are already experienced with this process.

First of all, uninstall any other version of Qpdf Tools that are installed (including the .deb package), and install GhostScript and QPDF, after all, Qpdf Tools is just an interface and without them, the program will not work.

Then do the git clone of the project:

    git clone https://github.com/silash35/qpdftools.git

Check if you have installed the necessary build dependencies to compile the project. For Debian based distributions they are described in the [control file](https://github.com/silash35/qpdftools/blob/master/packages/dpkg/qpdftools/debian/control), in the "Build-Depends" line (You don't need to install the "debhelper" package as it is only needed to make the .deb package). In other distributions, the same packages are needed, but they may come under different names.

Finally, open the terminal in the project folder and run the following commands:

    mkdir build
    cd build
    cmake -DCMAKE_BUILD_TYPE=Release ..
    make

and then the process of compiling Qpdf Tools will start. When it finishes, run the command below as root (sudo) to install Qpdf Tools in your system:

    make install

### Uninstall

To uninstall Qpdf Tools when installed using the "make install" command, just manually delete all the files described in the "install_manifest.txt" file.

A more dangerous alternative, if you are in a hurry, is to run the command below as root:

    sudo xargs rm < install_manifest.txt

to automatically delete each of the files