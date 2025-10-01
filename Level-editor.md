## The level editor

The level editor is a custom made editor that provides you with the tools to build, fill, test and export levels to use or test with in game. 

### Building
Building the level works with a tilemap which can hold different terrains that you can use in the editor. 

### Filling with entities
The entities get loaded based on the system described in the [Modular Systems](https://github.com/Longliverosa/longliverosa-game/wiki/Modular-systems) page. There are some extra checks in place to make sure only one Player entity can be placed in order to not accidentally create weird behaviour.

When you place entities, it stores a entity placeholder containing the information of the entity on the place you clicked. 
Once the level gets loaded somewhere, it replaces all these placeholders with their respective scenes.

### The testing system
If you have created a level you can easily test it by clicking on the test button. Once you do this is saves the currently made level in a Temp.tscn file which it then loads for you to play. After you are done testing, it tries to delete the file again in order to not clutter the folder.

### Exporting 
When you have created a level and are done editing, you can export it in order to use it in the game. 

When you click on the save button it saves the current level to "res://Scenes/LevelEditor/saved_level.tscn". You can then move and rename this file to the correct place and give it a descriptive name. If you want to make sure it shows up in the level selector, make sure to also create a levelbase resource with the new level as the scene.

## Editing an existing level
Levels made with the level editor can still be edited after you have worked on a different level.
When the level editor starts it checks if the file 'saved_level.tscn' exists in the LevelEditor folder, if it does, it loads it.
Make sure you use the exact name as shown here and that you put it in the correct folder, otherwise it will fail to find it.