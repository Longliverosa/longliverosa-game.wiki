## Modular systems

We want to make sure the different systems that are in place in the game are very modular and easy to work with in order to make it easy for others to understand what is going on and to make it more accessible to contribute. 

Currently there are three of these systems in place.
One for the levels and two for the enemies and tilesets in the level editor.

The systems work in such a way that if you add a resource in the correct folder, the game will automatically see it at startup and use it in the correct places. Thus making sure the person making it does not have to program anything to get their asset in the game.


## How the assets get found

The system uses an autoload in order to load the levels.

```gdscript
func load_levels():
	for file in get_all_file_paths("res://Scenes/Levels"):
		var level = load(file)
		if(level is LevelBase):
			all_levels.append(level)

func get_all_file_paths(path: String) -> Array[String]:
	var file_paths: Array[String] = []
	var dir = DirAccess.open(path)
	dir.list_dir_begin()
	var file_name = dir.get_next()
	while file_name != "":
		var file_path = path + "/" + file_name
		if dir.current_is_dir():
			file_paths += get_all_file_paths(file_path)
		else:
			file_paths.append(file_path)
		file_name = dir.get_next()
	return file_paths
```

As shown here, the script goes through all files in the specified folder and checks if they implement the class 'LevelBase'. If so, they get added to the list.

The 'LevelBase' class is a very simple Godot resource file which holds a few properties:
```gdscript
extends Resource
class_name LevelBase

@export var name : String = ""
@export var order : int = 0
@export var id : int = -1
@export var depends_on : int = -1
@export var scene : PackedScene 
@export var icon : Texture2D 

var locked : bool = false
var completed : bool = false
```

These properties can be used to easily make the levels depend on the completion of each other and configure some base information that will be shown in the level select screen.


## Enemy system
The enemies get loaded using a similar system as the level select system. 
```gdscript
for file in LevelLoader.get_all_file_paths("res://Scenes/Entities"):
    var entity = load(file)
    if(entity is EntityBase):
        entities.append(entity)
```

Except in this case it checks whether the files are of type EntityBase. Another simple Godot resource which holds some information about the enemy itself.