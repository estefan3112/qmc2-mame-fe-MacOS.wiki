This is an attempt to revive the QMC2 documentation, as created by the (late) Rene Reucher, whichcurrently is only available in the Web Archive:

https://web.archive.org/web/20230217025025/https://wiki.batcom-it.net/index.php/The_%27ultimate%27_guide_to_QMC2

# Introduction

QMC2 is a graphical front-end based on [Qt](https://www.qt.io/) for the great [M.A.M.E.](https://mamedev.org/) emulator. As a front-end it needs access to the emulator binary (executable file) and some of its data in order to be useful in any way.

Binary QMC2 packages are meanwhile created for many platforms and distributions. They should either include everything else that's required or take care of any package dependencies, which usually does not mean that MAME is automatically included as well.

Building QMC2 from source requires a bit more than that and is described in [this FAQ](https://web.archive.org/web/20230217025025/https://wiki.batcom-it.net/index.php/QMC2_FAQ#Build_and_installation_instructions_for_specific_distributions).

# Required MAME version

Since QMC2 0.242 the required minimum version of MAME is 0.242! If you're not using this version (at least), please upgrade MAME before going on.



