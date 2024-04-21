# MacOS - Apple Silicon
The easiest way for you is to copy and paste the following into an .sh file locally, make it executable and run it on your machine. This .sh file works fine on my machine.

Note: With the below script, you are cloning the original upstream repository, not this one.

> #! /bin/zsh <br>
> cd /Users/xxxxxxxxxx/Downloads <br>
> git clone --recursive https://github.com/qmc2/qmc2-mame-fe <br>
> cd qmc2-mame-fe <br>
> echo 'export PATH="/opt/homebrew/opt/qt@5/bin:$PATH"' >> ~/.zshrc <br>
> export LDFLAGS="-L/opt/homebrew/opt/qt@5/lib" <br>
> export CPPFLAGS="-I/opt/homebrew/opt/qt@5/include" <br>
> export PKG_CONFIG_PATH="/usr/local/opt/qt@5/lib/pkgconfig" <br>
> qmake -makefile -o Makefile.qmake -spec macx-clang VERSION=0.244 QMC2_MINGW=0 SDL=2 TARGET=qmc2-sdlmame CONFIG+=warn_off CONFIG+=release 'DEFINES+=QMC2_SDLMAME QMC2_VERSION=0.244 BUILD_OS_NAME=Darwin BUILD_OS_RELEASE=23.3.0 BUILD_MACHINE=arm64 PREFIX=/usr/local QMC2DATADIR="/Library/Application:Support" SYSCONFDIR="/Library/Application:Support" QMC2_JOYSTICK=1 QMC2_PHONON=0 QMC2_MULTIMEDIA=1 QMC2_FADER_SPEED=500 QMC2_GIT_REV=beaf02d QMC2_MAC_UNIVERSAL=0 QMC2_BROWSER_EXTRAS_ENABLED QMC2_BROWSER_PLUGINS_ENABLED QMC2_BROWSER_JAVA_ENABLED QMC2_BROWSER_JAVASCRIPT_ENABLED QMC2_YOUTUBE_ENABLED QMC2_BUNDLED_MINIZIP QMC2_BUNDLED_ZLIB' qmc2.pro <br>
> make IMGSET=cubes -j8 <br>
> sudo make install <br>
> xattr -cr /Applications/qmc2/qmc2-sdlmame.app <br>
> sudo chmod -R 775 /Applications/qmc2/qmc2-sdlmame.app <br>

