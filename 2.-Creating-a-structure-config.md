In your folder you'll have to make another called `structure_config`. In this folder you will create files which will add configs for the structures you want.
To create a config create a new json file.
The file structure should look like this:
```
{
  "name": "a_different_file_name",
  "path": "<CONFIG_DIR>/cristellib",
  "header": "Welcome to my cool config, which lets you disable the structures you don't like!",
  "config_type": "ENABLE_DISABLE",
  "comments": {
    "ancient_cities": "A dark city at the bottom of the World",
    "buried_treasures.spacing": "Set the spacing of the buried treasure structure set"
  },
  "structure_sets": [
    {
      "modid": "minecraft",
      "structure_set": [
        "minecraft:ancient_cities",
        "minecraft:buried_treasures"
      ]
    },
    {
      "modid": "t_and_t",
      "structure_set": [
        "towns_and_towers:towers",
        "towns_and_towers:towns"
      ]
    }
  ]
}
```
#### Required Fields
- **"name"** specifies the name of the config file.
- **"path"** specifies the path where the file will be located. Put `<CONFIG_DIR>/` at the beginning of your path to start the path in the config directory. E.g. if you put there `<CONFIG_DIR>/cristellib` your config will be in `<minecraft-instance>/config/cristellib/`.
- **"config_type"** specifies, if the config will be for editing the placement (`PLACEMENT`), or if it is for enabling/disabling (`ENABLE_DISABLE`) a structure (there is no combined version yet).
- **"structure_sets"** in this array you have to put every structure set, which should be in the config. The **"modid"** specifies in which mod container the structure set file should be searched, and the **"structure_set"** parameter defines the location.

#### Optional Fields
- **"header"** is the text, which will be at the top of your config file.
- **"comments"** is a map where the keys indicate the location where the comment should appear.
