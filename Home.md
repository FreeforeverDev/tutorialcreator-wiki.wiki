# TutorialCreator Wiki


## Commands & Permissions
**Commands**
* **/tutorials** - View all tutorials you are allowed to start.
* **/tutorial \<tutorial>** - Start a tutorial for yourself.
* **/tutorial \<tutorial> \<player>** - Start a tutorial for another player.
* **/tutedit \<tutorial>** - Create / Configure a tutorial using the tutorial editor.
* **/tutedit** - View all tutorials and plugin options.
* **/tutreload \<config | tutorials>** - Load the config or tutorials from the saved file. Be careful not to overwrite unsaved tutorial changes!
* **/abort** - Exit the chat input

**User Permissions**

* tutorialcreator.startvillager.\<tutorial> - Start a tutorial by right-clicking the villager`
* tutorialcreator.startvillager.* - Start all tutorials by right-clicking the villager
* tutorialcreator.startcommand.\<tutorial> - Start a tutorial by using /tutorial \<tutorial>
* tutorialcreator.startcommand.* - Start all tutorials by using /tutorial \<tutorial>

**Admin permissions**

* _tutorialcreator.edit_ – Access the /tutedit command to edit tutorials via the gui
* tutorialcreator.forcetutorial – Start tutorials for other plays
* tutorialcreator.bypassinvis – See players that are currently in a tutorial
* tutorialcreator.removevillager – Shift-rightclick villagers to open the villager-gui

## FAQ / Common Problems
How can I delete the tutorial villager?
> Do a shift-rightclick on the villager to open the Villager-GUI.

Player falls out of the air at the end of the tutorial.
> Make sure you add a delay at the end of the tutorial.

Why can't the player hear a certain sound?
> Make sure you are using the correct sound for your version of Minecraft ([sounds for latest version](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Sound.html)) and that you teleport first and then play sounds, as sounds are played relative to the player's position. 

I can see the players that are in a tutorial.
> Players in tutorials are hidden from others by default. You can still see them with the tutorialcreator.bypassinvis permission.

Players receive messages from other plugins during the tutorial.
> Optionally, you can install the correct version of [ProtocolLib](https://www.spigotmc.org/resources/1997/). TutorialCreator will then try to intercept messages from other plugins. 

Invalid input error message when configuring an action.
> Some chat plugins cause problems with chat input. Try using TutorialCreator without the chat plugin / change the chat formatting.

***

Development and distribution of TutorialCreator server plugin by Freeforever on spigotmc.org and builtbybit.com. Link: [TutorialCreator](https://www.spigotmc.org/resources/tutorialcreator-your-ultimate-server-tutorial-solution.53439/)