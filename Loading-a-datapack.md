In your folder you'll have to make another called `data_packs`. In this folder you will create files which will load the datapacks you want.
In the folder you need to create a new json file with any name you like.
The file structure of the file should look like this:
```
{
  "location": "modid:a_folder/pack_folder_name",
  "display_name": "Display Name of your Pack",
  "conditions": [
    {
      "type": "mod_loaded",
      "mod": "wwoo"
    }
  ]
}
```
or like this:
```
{
  "packs": [
    {
      "location": "modid:a_folder/pack_folder_name",
      "display_name": "Display Name of your Pack that loads above the other one",
      "conditions": [
        {
          "type": "mod_loaded",
          "mod": "waystones"
        }
      ]
    },
    {
      "location": ""modid:a_folder/pack_folder_name2",
      "display_name": Display Name of your Pack that loads below the other one",
      "conditions": [
        {
          "type": "mod_loaded",
          "mod": "wwoo"
        }
      ]
    }
}
```

#### Required Fields
- **"location"** specifies the mod file and the folder where the datapack is located. E.g. if you put there `"towns_and_towers:resources/t_and_t_wwoo_tag_patch"` cristellib will try to load a pack in the mod file `towns_and_towers` and in it's subfolder "resources/t_and_t_wwoo_tag_patch".
- **"display_name"** specifies the name of the pack shown in the datapack selection screen.

#### Optional Fields
- **"packs"** an array that allows packs to be loaded in a specific order. The pack at the top will be loaded above the others and so on.
- **"conditions"** in this array you put every condition which is required for the pack to load. **"type"** defines which type of condion comes next.

##### **List of all current conditions:**
- **"mod_loaded":**
  - **"mod"** is the modid of the mod that must be present for this condition to be true.
- **"mod_loaded_with_version":**
  - **"mod"** is the modid of the mod that must be present for this condition to be true.
  - **"version"** is the required version of that mod. Use one of these comparators: `>=` `<=` `>` `<` `=` and then the actual version. E.g. for greater or equal `">=2.0.0"` 

If you need more conditions or you have other feature suggestions contact me!