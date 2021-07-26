## System Requirements
* Window 7 with Service Packs or newer
* [Visual C++ 2015 Redistributable](https://go.microsoft.com/fwlink/?LinkId=615459)
## Install
If already have AAUnlimited installed, you don't have to install AAUnlimited again. Just unpack and overwrite the existing `AAUnlimited` folder to update your current install. Never, under no circumstances, shall you delete any file inside the AA2Unlimited folder.

1. Download the latest AAUnlimited package from the [release page](https://github.com/aa2g/AA2Unlimited/releases)
2. Unpack the `AAUnlimited` folder anywhere you please. Preferably close to the game installation.
3. Double click `install.bat` in the `AAUnlimited` folder. In the patcher window that opens, check that the shown exe file locations are your default play/make launchers. If they are not, click on the "..." buttons to select the appropiate files.
4. Click on "OK" to patch the game.

    _**Warning: This will modify your game. Consider backing up your files before patching**_
5. You can now play the game. ~~You don't have to run AAUnlimitedExe or AAFace or a Locale Emulator anymore.~~ Simple as that

## Updating
Download the latest AAUnlimited and just extract it into your existing AAUnlimited folder. Override all conflicts. Do not patch the exes again. Do NOT run `install.bat` again.

### Usual gotchas when updating:
- Some scripts don't like your past script settings. Open `savedconfig.lua` in notepad, and delete line starting with mod= (very long line, hit shift-end to jump at the end of it)
- When everything fails, delete old `AAUnlimited` folder, and place a new version there. There is no need to run the patcher again, as long the folder name is the same. You might want to preserve your `AAUnlimited\poser` folder since that's where the poses and props are stored and the `forcedconfig.lua` if you're using AA2Mini/AA2MiniPPX.

## AA2MiniPPX
AA2MiniPPX is a repack of AA2 that includes AAUnlimited, and it is highly recommended that you use it. Your game will be more stable, it will run faster, and it is much more compact, it's only 3gb and it doesn't require installation. All important mods for it are available in the ppx format and are also just drag and drop, they don't require AA2Install/Wizzard. Read more information on that [here](https://docs.google.com/document/d/e/2PACX-1vS8Ap6CrmSNXRsKG9jsIMqHYuHM3Cfs5qE5nX6iIgfzLlcWnmiwzmOrp27ytEMX03lFNRR7U5UXJalA/pub).