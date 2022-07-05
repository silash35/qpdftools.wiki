# Contributing

If you are here you want to help, thank you very much. Well, so I will list some ways:

- Use Qpdf Tools and find bugs. It's easy, you don't even need to know programming. If you find any bugs, create an issue, so I can fix them.
- Do you know any different languages? Help us translate the program for more people to have access to Qpdf Tools.
- Create and maintain packages for other Linux distributions.
- Put your hand on the code and add new features to Qpdf Tools or fix some issues. Improve the code in some way.
- Contribute to the project [Ghostscript](https://www.ghostscript.com/). Just because it's a large, well-maintained project doesn't mean new help isn't welcome.
- Contribute to the project [QPDF](https://github.com/qpdf/qpdf). The people there need help too.
- Contribute to the project [Stapler](https://github.com/hellerbarde/stapler). Qpdf Tools no longer uses Stapler, but we continue to wish success to the project that was part of our history.

# Workflow

What stages of Qpdf Tools development? Here is a guide for not getting lost (This guide also helps me to remember what I have to do).

1. As the project is still small, there is no need to fully implement git-flow. Only 2 branches are sufficient for now.
   New features are developed in the "develop" branch and from time to time this branch is merged with the master. Whenever relevant, a new release is created using [Semantic Versioning](https://semver.org/) X.Y.Z.
2. When a new release is released, it is necessary to update the version number in the following project files:
   - CMakeLists.txt
   - resources/io.github.silash35.qpdftools.appdata.xml
3. If the application's icon was updated, it is necessary to update every available sizes.

All you need to is get into the resources directory and run generateIcons script:

```shell
./generateIcons.sh
```

4. Then it is necessary to update the [AUR package](https://aur.archlinux.org/packages/qpdftools/), updating the PKGBUILD file in the packages folder of this repository. A Github Action will publish to AUR automagically

5. Next, you need to update the Debian Package, both in the PPA and in the release. The files that will need attention are:
   - debian/changelog (use date command (`LANG=C date -R`) to get the new date to put in the changelog)
   - debian/control
   - The Publish on Launchpad Workflow (ppa.yml)

A Github Action will publish to Launchpad PPA automagically.