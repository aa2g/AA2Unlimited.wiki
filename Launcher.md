# Launcher 


## Graphics
After running the game, you will be presented with the following window:

![](https://i.imgur.com/97HZpkm.png)

Most of the features here are self-explanatory. But here are some things you should keep in mind
- **Resolution** - You can write custom values if you want.
- **Blur** - Using blur might cause some issues.
- **Software Vertex Processing** - Uses the CPU, and not the dedicated graphics card, to display 3D graphics. 


***


## Settings & Toggles

Here is where you configure a lot of options.

![](https://i.imgur.com/lRHwvZh.png)

### Settings

- **Default log priority** - Set what messages will show up in the console window, and in logfile.txt in the AAU folder. If you set it to **critical** it will list only critical failures. If you set it to **spam**, it will catch all messages. It is recommended to keep this on **info**.
- **Modcard files** - AAU can embed assets into cards. Those cards are called modcards. When a card is loaded in editor or play for the first time, those assets are extracted. This setting is for how you want to handle that extraction: 
   - Ask - Before extraction, display a popup listing all new files that will be extracted and where they will be extracted.
   - Always extract - No-prompt extraction of all new mod files. Old files will not extract/overwrite your existing files.						
   - Don't extract - Nothing is extracted and modcards won't look right unless you already have their materials by other means.
- **Screenshot Format** - Set the screenshot format for the game and the Maker.	
- **pp2 settings** - Only for installs that use pp2. Don't touch if you don't know what it does already. 

### Toggles

- Use ux theme	- Set launcher UI cosmetic setting. 						
- AAU edit dialogue on top - Force the AAU edit dialogue to stay on top of the Maker render window.						
- Mesh/texture overrides/hooks - Enable/disable reading AAU overrides.
- H AI - Enable/disable H-AI for Scheming forcing.
- Evil lovers H-AI - Enable/disable H-AI for Evil daily-H.
- Triggers and Modules - Enable/disable the UI for, and effects of, Triggers and Modules.
- .pp file shadowing/sets - Enable/disable reading shadow sets.	
- Reorder H buttons - Enable/disable infinite pose buttons in H-mode.						
- Use .pp2 resource loader - Enable/disable the use of .pp2-format mods. 
- Enable .pp2 defrag/profiling - Enable/disable .pp2 background functionality that makes them load even faster. Keep it on.						
- Use .ppx resource loader - Don't touch if you don't know what it does already. Ask in the help center if curious.						
- MkIII (chinpo .bmp -> .tga texture) - Enable/disable the tga genital textures for the 3D uncensors (Mk III, Ex-S, etc). Do not enable if using SVII or censored.					
- List card file names - Display cards by their browser file names instead of their character names.						
- Show subtitles - One of two toggles required to enable/disable subtitles. See the Scripts tab.		

## Scripts

Configure even more additional options.

![](https://i.imgur.com/AMHHJmJ.png)

- **Subtitles** - 