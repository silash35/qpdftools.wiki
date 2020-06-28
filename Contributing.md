# Contributing

If you are here you want to help, thank you very much. Well, so I will list some ways:

* Use Qpdf Tools and find bugs. It's easy, you don't even need to know programming. If you find any bugs, create an issue so I can fix them.
* Do you know any different languages? Help us translate the program for more people to have access to Qpdf Tools.
* Contribute to the project [Stapler](https://github.com/hellerbarde/stapler). The people there need help too.
* Create and maintain packages for other Linux distributions.
* Put your hand on the code and add new features to Qpdf Tools or fix some issues. Improve the code in some way.

# Workflow

What stages of Qpdf Tools development? Here is a guide for not getting lost (including myself).

1. As the project is still small, there is no need to fully implement git-flow. Only 2 branches are sufficient for now.
New features are developed in the "develop" branch and from time to time this branch is merged with the master. When this occurs, a new release is created using [Semantic Versioning](https://semver.org/) X.Y.Z (when z = 0, z is omitted).
2. When a new release is released it is necessary to update the version number in the following project files:
   * CMakeLists.txt
   * resources/qpdftools.desktop
3. Then it is necessary to update the [AUR package](https://aur.archlinux.org/packages/qpdftools/), updating the PKGBUILD file both in AUR and in the [qpdftools- packages](https://github.com/silash35/qpdftools-packages) repository
4. Next, you need to update the Debian Package, both in the PPA and in the release. The files that will need attention are:
   * debian/changelog
   * debian/control
   * debian/postinst
   * debian/postrm

When everything ready, time to run the commands:

`debuild -S`

`debsign qpdftools_VERSION_source.changes`

`dput ppa:silash35/qpdftools qpdftools_VERSION_source.changes`