1. Install Wine Staging branch from WineHQ repositories (currently at 6.10)

    https://wiki.winehq.org/Download

    Setup Example:

    `sudo dpkg --add-architecture i386`

    `wget -nc https://dl.winehq.org/wine-builds/winehq.key`

    `sudo apt-key add winehq.key`

    `sudo add-apt-repository 'deb https://dl.winehq.org/wine-builds/ubuntu/ focal main'`

    `sudo apt update`

    `sudo apt install --install-recommends winehq-staging`


2. Install runtimes from 'extra' folder.

3. Add Japanese locale.

    `sudo locale-gen ja_JP.UTF-8`

4. Run Wine with Japanese locale.

    `LANG="ja_JP.UTF-8" wine AA2Edit.exe`

    OR

    `LANG="ja_JP.UTF-8" wine AA2Play.exe`

5. If your graphics card supports Vulkan, enable win10fix and change dxd9 variant to DXVK.