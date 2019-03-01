![](https://i.imgur.com/JyFDvxh.jpg)

Like the Honey Select/Custom Maid 3D 2 posers, this allows you to freely move the bones of a character (or characters) to make custom poses.

### Starting the poser

Enable the poser in the [launcher's scripts tab](https://github.com/aa2g/AA2Unlimited/wiki/Launcher-Options#scripts). You can configure its settings by pressing the Settings button on the right of the launcher.

Once you are in the Maker OR the Game and can see a high-poly model, **press F12 to activate the poser**. This will open 2 windows, the Quickload window and the Editing window.		


### File locations
Poser files, including pose files, scene files, and props, are saved in the AAU\poser folder, as shown below:

![](https://i.imgur.com/wNHkIKG.png)

- Charitems - Old-style props, which are saved as .xx files and contain an AA2 skeleton to bind the prop with respect to the loaded character.							
- Items - New-style props, which are saved as .xx files and do not contain an AA2 skeleton to bind the prop with respect to the loaded character.							
- Poses - Poses are saved as .pose files, which are text files. Downloaded old poses can be converted by simply adding the file extension.							
- Scenes - Scenes are saved as .scene files, which are text files.	

More information on all these files can be found below.							


## Quickload menu	
Save/Load poses and scenes for quick future access.

![](https://i.imgur.com/vk5E8gb.png) ![](https://i.imgur.com/lgPR6HA.png)

- Poses/Scenes tabs - Select whether you are loading a pose (1 character) or a scene (unlimited characters, props, and camera position)							
- Search Box - Search for a pose/scene by name. Only looks for a character string, so if you type "spo" above it will include "00_Spock" in results.							
- Selection Box - List all poses/scenes that you have saved in their respective folders. Click to select.							
- Pose/Scene field - The name of the selected pose/scene. Write in a name to save as a new file.							
- Load - Load the selected pose/scene.							
- Save - Save the pose/scene with the name written into the name field. Overwrites same-name files without a prompt, so check first before saving!							
- Locks - Enable a lock to prevent loading a pose/scene from changing the locked option for all loaded entities. 							
  - World Bone - Lock the world bone (the recommended bone for setting a character's location in space).							
  - Face - Lock facial expression.							
  - Props - Lock all loaded props.							
  - Camera - Lock camera angle.							
- Delete - Delete the selected pose/scene. There is a popup second-check to prevent accidental deletion. 							
- Animation - Select **base pose**. Pose 0 is present in all situations, while any pose 1 and above varies depending on setting (clothing screen, sex, etc).							
- Reset Pose - Reset all changes made to the **base pose**			


When making/naming poses, consider using the following naming convention to help people know where to use the pose:									
 - T_posename - T-stance pose 0	*As previously stated, poses made with base pose 0 can be used in any situation/location in the game.						
 - M_posename - Clothing Screen	M is for "Maker" since the clothing area uses your Maker pose files.						
 - D_posename - Dialogue							
 - I_posename - H-intros							
 - H_posename - H-positions							
 - B_posename - Bukkake							
 - For two-character poses like sex positions, name the poses posename_0 and posename_1 respectively. (Don't forget to save the pose for both characters when posing 2 at once, since it only saves the pose for the selected character)								
									