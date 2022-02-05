# Why don't we use Stapler anymore?

As of version 2.0, Qpdf Tools no longer uses Stapler to manipulate PDFs and instead uses QPDF. The main reasons for the change were:

- Stapler does not have a .deb package. So whenever someone installed Qpdf Tools on a debian-based distribution, a script was run that installed Stapler through the Python package manager (The Pip).
- Stapler is not in the official Arch Linux repositories. That means it was installed from the AUR whenever someone installed Qpdf Tools on Arch Linux.
- Stapler is no longer being properly maintained. It's not officially discontinued, but it's been a while since the last commit.
- Stapler sometimes doesn't work properly and gives errors with some files.
- QPDF is available in the official repositories of major distros, which makes the packaging and installation process much easier and safer.
- QPDF is written in C++ which makes it faster than Stapler (made in Python).
- It makes a lot more sense for a program called Qpdf Tools to be based on QPDF

This change doesn't mean that Stapler is a bad program and shouldn't be used anymore. Just that at the moment QPDF better matches the needs of Qpdf Tools. Finally, I would like to thank the developers of Stapler for taking the time to develop the program that made Qpdf Tools possible.
