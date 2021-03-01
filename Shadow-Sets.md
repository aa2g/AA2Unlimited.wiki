Shadow sets allow you to override any component in a .pp file in real-time with any same-named component.					
The order that AAU loads shadow sets, based on pp files with the same name, is:					
1. 	Extracted pp folders in the data/ folders				
1. 	Enabled Shadow Set folders in the data/sets/ folders (make and play)				
1. 	Encrypted pp2 files in the data/ folders (see the page about these files)				
1. 	Encrypted pp files in the data/ folders				
There is no layered override in this process. It loads the first one it sees in the above order and then stops.					
In other words, if you have versions of a file present at all 4 levels it only loads the extracted pp folder version. 					
If the file gets replaced twice in the same type of set, the folder that is first in alphanumeric order gets priority. 					
					
Type 1 shadows are not advised to use at all. It can create confusion if you forget to remove a backup.					
If you replace a pp file while you have an unchanged extracted folder of that pp, the folder takes priority.					
					
Type 2 shadow sets are the cool thing:					

![](https://i.imgur.com/nXYrPl0.png)

In this example of a play/data/sets/ folder, sets preceded with an exclamation point (!) are enabled, while ones without it are disabled.								
You can enable or disable a set at any time by adding or removing that !, and you will see the effect on next load of the affected file(s).								
Once you make the change, simply reload the thing you're editing. For the Maker, press a height button. For a 3D Room, change the sex pose. And so on.			

The inside of a shadow set folder looks like this. 								

![](https://i.imgur.com/tW395pW.png)

This example is a simple snowflaking background/border set.								
								
*	Set name - This part, with the !, is arbitrary but must be unique to your set for obvious reasons. It can also be changed at the local level if conflicts arise.					
*	PP folder - The folders inside the shadow set are formatted like AA2Install/wizzard mods. Make folders for the pp files that will have filed overridden by the set. Since this is the format, it is very easy to convert a wizzard/AA2Install mod into a shadow set. Important to note that you CANNOT "create" new pp files in this way. You can only edit existing pp files by adding new files to them, or by overriding existing files already within them.					
*	Files - Within each folder you place the files that you want to see overriding the existing game's files. Much like AA2Install mods you can also add entirely new files through this method. 					
								
### Notes		
- Certain list files only load once, at the start of the game. As such, these specific files cannot be updated in real-time.					
- You must place sets in the appropriate data folders to find the pp files they are overriding. Play sets in \play\data\, Maker sets in \maker\data\. AA2Mini and AA2MiniPPX both have those merged into one folder.
- Regarding load priority, the game seems to favor pp naming convention priority over filetype priority. In other words, is a personality is available as both standalone and in a personality pack, and you have both in your data folder, the names of the p00 files for those two verions will determine which is loaded, not whether one is pp2 or one is a shadow set. In file names, numbers have higher priority than letters (so p00_00_77.pp will load instead of p00_00_HEXA.pp2).	


### Downloads 				

- [UI Mods](https://mega.nz/#F!A0wjkRRA!AzKu7fWo2dowL_o75veW0Q)				
- [Gay Sex](https://mega.nz/#F!hUZ0CCZA!1wT8AxSaGlxSQlrGJZS4tw)				
- [Uguu Low Poly Eyes](https://mega.nz/#!QZtgGCrT!m-ooY1QR9BUZHlcr-L8DOIbT9xQtiABLt_lY1TIbAa4)					