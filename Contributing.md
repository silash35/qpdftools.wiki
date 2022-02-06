# Contributing

If you are here you want to help, thank you very much. Well, so I will list some ways:

- Use Qpdf Tools and find bugs. It's easy, you don't even need to know programming. If you find any bugs, create an issue so I can fix them.
- Do you know any different languages? Help us translate the program for more people to have access to Qpdf Tools.
- Create and maintain packages for other Linux distributions.
- Put your hand on the code and add new features to Qpdf Tools or fix some issues. Improve the code in some way.
- Contribute to the project [Ghostscript](https://www.ghostscript.com/). Just because it's a large, well-maintained project doesn't mean new help isn't welcome.
- Contribute to the project [QPDF](https://github.com/qpdf/qpdf). The people there need help too.
- Contribute to the project [Stapler](https://github.com/hellerbarde/stapler). Qpdf Tools no longer uses Stapler, but we continue to wish success to the project that was part of our history.

# Workflow

What stages of Qpdf Tools development? Here is a guide for not getting lost (This guide also helps me to remember what I have to do).

1. As the project is still small, there is no need to fully implement git-flow. Only 2 branches are sufficient for now.
   New features are developed in the "develop" branch and from time to time this branch is merged with the master. Whenever relevant, a new release is created using [Semantic Versioning](https://semver.org/) X.Y.Z (when z = 0, z is omitted).
2. When a new release is released it is necessary to update the version number in the following project files:
   - CMakeLists.txt
   - resources/io.github.silash35.qpdftools.appdata.xml
3. If the application's icon was updated, it is necessary to update every available sizes.

All you need to is get into the resources directory and run the following commands:

```shell
find . -name "*.png" -type f -delete
```

```shell
for x in 16 22 24 32 36 48 64 72 96 128 192 256 512 ; do inkscape -o hicolor/${x}x${x}/apps/io.github.silash35.qpdftools.png -w ${x} io.github.silash35.qpdftools.svg ; done
```

Do not forget to manually update the "hicolor/scalable" folder

4. Then it is necessary to update the [AUR package](https://aur.archlinux.org/packages/qpdftools/), updating the PKGBUILD file both in AUR and in the packages folder of this repository.
   To update the md5sums you will need to run this command:

```shell
updpkgsums
```

Remember to run this command inside the AUR repository (ALWAYS the SSH repository, never the HTTPS):

```shell
makepkg --printsrcinfo > .SRCINFO
```

5. Next, you need to update the Debian Package, both in the PPA and in the release. The files that will need attention are:
   - debian/changelog (use date command (`LANG=C date -R`) to get the new date to put in the changelog)
   - debian/control
   - debian/postinst
   - debian/postrm

If you are doing this for the first time, you will need to install the devscripts package:

```shell
sudo apt install devscripts
```
And of course, download the source code in the [releases](https://github.com/silash35/qpdftools/releases) page and rename it using the follow structure, substituting VERSION for the version of the package:

`qpdftools_VERSION.orig.tar.gz`

When everything ready, time to run the commands:

```shell
debuild -S
```
```shell
debsign qpdftools_VERSION_source.changes
```
```shell
dput ppa:silash35/qpdftools qpdftools_VERSION_source.changes
```

**Not on Ubuntu?** Don't freak out! You will just need to make run this command:

```shell
sudo debootstrap --arch amd64 focal /ubuntu http://archive.ubuntu.com/ubuntu
```

When the command finishes to execute, you will have the Ubuntu focal installed on /ubuntu folder. Now just do a chroot:

```shell
sudo chroot /ubuntu
```

For some reason, the `debsign` command doesn't work inside the chroot environment, so you will have do execute outside the chroot. You will need to install the `devscripts` package
