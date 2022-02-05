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

Check if you have installed the necessary dependencies in your distribution to compile a project in Qt. If you don't know, just install Qtcreator (In Debian-based distros, such as Ubuntu and Linux Mint, it is also necessary to install the "qt5-default" package).

Finally, open the terminal in the project folder and run the following commands:

    mkdir build
    cd build
    cmake -DCMAKE_BUILD_TYPE=Release ..
    make

and then the process of compiling Qpdf Tools will start. To install, run the command below as root (sudo)

    make install

If you want to uninstall the program, you will need to remove each file manually. If you are in a hurry you can use the two commands below, they will remove all files installed by the `make install`, but its not recommended that you use them. Use by your own risk:

    sudo rm /usr/bin/qpdftools /usr/share/icons/hicolor/256x256/apps/qpdftools.png /usr/share/icons/hicolor/scalable/apps/qpdftools.svg /usr/share/icons/hicolor/96x96/apps/qpdftools.png /usr/share/icons/hicolor/512x512/apps/qpdftools.png /usr/share/icons/hicolor/72x72/apps/qpdftools.png /usr/share/icons/hicolor/16x16/apps/qpdftools.png /usr/share/icons/hicolor/36x36/apps/qpdftools.png /usr/share/icons/hicolor/32x32/apps/qpdftools.png /usr/share/icons/hicolor/192x192/apps/qpdftools.png /usr/share/icons/hicolor/64x64/apps/qpdftools.png /usr/share/icons/hicolor/22x22/apps/qpdftools.png /usr/share/icons/hicolor/24x24/apps/qpdftools.png /usr/share/icons/hicolor/48x48/apps/qpdftools.png /usr/share/icons/hicolor/128x128/apps/qpdftools.png /usr/share/applications/qpdftools.desktop /usr/lib/qpdftools/*

    sudo rmdir /usr/lib/qpdftools
