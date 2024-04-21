This is an attempt to revive the QMC2 documentation, as created by the (late) Rene Reucher, whichcurrently is only available in the Web Archive:

https://web.archive.org/web/20230217025025/https://wiki.batcom-it.net/index.php/The_%27ultimate%27_guide_to_QMC2

# Introduction

QMC2 is a graphical front-end based on [Qt](https://www.qt.io/) for the great [M.A.M.E.](https://mamedev.org/) emulator. As a front-end it needs access to the emulator binary (executable file) and some of its data in order to be useful in any way.

Binary QMC2 packages are meanwhile created for many platforms and distributions. They should either include everything else that's required or take care of any package dependencies, which usually does not mean that MAME is automatically included as well.

Building QMC2 from source requires a bit more than that and is described in [this FAQ](https://web.archive.org/web/20230217025025/https://wiki.batcom-it.net/index.php/QMC2_FAQ#Build_and_installation_instructions_for_specific_distributions).

# Required MAME version

Since QMC2 0.242 the required minimum version of MAME is 0.242! If you're not using this version (at least), please upgrade MAME before going on.

# Starting QMC2 for the first time

When QMC2 is started for the first time, you'll be presented with the setup wizard that will guide you through the initial setup of QMC2: 

<img width="628" alt="Bildschirmfoto 2024-04-21 um 19 10 06" src="https://github.com/estefan3112/qmc2-mame-fe-MacOS/assets/24915559/3222fe1d-3f06-4f06-a654-8fcc9126a3f1">

Later on the classic welcome screen will be displayed when you pass the -r (reconfigure) argument on the [QMC2 command line](https://web.archive.org/web/20230217025025/https://wiki.batcom-it.net/index.php/The_%27ultimate%27_guide_to_QMC2#Command_line_arguments_2), or by selecting the Relaunch setup wizard item from the Tools menu in QMC2's main menu-bar. From there you can also relaunch the setup wizard again if you like. Both ways allow you to easily change the most important emulator related settings - i.e. to select a different emulator binary or switch to another GUI style / language - before actually starting up. All other settings will remain unchanged.

<img width="302" alt="Bildschirmfoto 2024-04-21 um 19 11 17" src="https://github.com/estefan3112/qmc2-mame-fe-MacOS/assets/24915559/0a47f4d6-8d0f-480a-bf97-cf24e1fd96e3">

When either the setup wizard is finished or the welcome dialog's OK button is pressed, QMC2's main widget will be opened and all required data will be read from the emulator (or from [caches](https://web.archive.org/web/20230217025025/https://wiki.batcom-it.net/index.php/The_%27ultimate%27_guide_to_QMC2#Cache_files_.2F_folders), if available).




