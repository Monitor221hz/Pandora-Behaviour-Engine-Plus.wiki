# Overview
One of Pandora's flagship features is graph injection, which refers to injecting a graph reference into a specific location in the vanilla graphs, merging any animation events, variables, and optionally animations. 

Not only does this system trump animlists in terms of efficiency and performance, but it also provides a way to port FNIS mods using just the generated hkx file from GenerateFNISForModders.exe

## Quickstart

Most cases for injection will be for injecting FNIS files from human animation packs. This section outlines the process to do so.

`Create empty mod` if using MO2, otherwise create a new mod folder manually. Inside of the mod folder, recreate this file structure. 

```
└───Pandora_Engine
    └───mod
        └───example
            │   info.ini
            │
            ├───0_master
            │   └───inject
            │       └───#0340
            │               FNIS_Example_Behavior.xml ...
            │
            ├───defaultfemale
            │   └───inject
            │           FNIS_Example_Behavior.xml ...
            │
            └───defaultmale
                └───inject
                        FNIS_Example_Behavior.xml ...
```
Note that the FNIS Behavior file must be an unpacked copy of the hkx found in the behaviors folder. 

Use hkxcmd to unpack 32-bit hkx files (recommended) and hkxconv to unpack 64-bit hkx files. Either way, the result will be parsed the same. Ensure the output files are changed to the .xml extension. There can be more than one xml file under the folders, and they will each be injected all the same.


`info.ini` should contain these fields and the relevant information:
```ini
name=
author=
site=
auto=null
```

An example of the Flufy Fox Poser for Pandora Patch
```
└───Pandora_Engine
    └───mod
        └───flufyfx
            │   info.ini
            │
            ├───0_master
            │   └───inject
            │       └───#0340
            │               FNIS_FlufyPose_Behavior.xml
            │
            ├───defaultfemale
            │   └───inject
            │           FNIS_FlufyPose_Behavior.xml
            │
            └───defaultmale
                └───inject
                        FNIS_FlufyPose_Behavior.xml
```
info.ini:
```ini
name=Flufy Fox Poser For Pandora
author=FlufyFox (patched by Monitor144hz)
site=https://www.nexusmods.com/skyrimspecialedition/mods/52338?tab=description
auto=null
```

That's all that has to be done for injecting into the human project.

## Breaking It Down

For injecting into other projects such as creatures, it gets more involved. To do this, one must have a surface level understanding of the actual function of the folder structure. 


```
└───Pandora_Engine
    └───mod
        └───{mod_code}
            │   info.ini
            │
            ├───{master_behavior_identifier}
            │   └───inject
            │       └───{state_machine_name}
            │               {behavior_xml} ...
            │
            └───{character_file} 
                └───inject
                        {behavior_xml} ...
            ...
```
### **mod_code** 
The unique namecode  of the actual patch. It is recommended to be short and can only consist of alphanumeric characters. 

### **master_behavior_identifier** 
The name of the main behavior hkx of the project. For humans this is `0_master`. In case of name conflicts between different projects, use the unique identifier as defined on the readme.

### **state_machine_name** 
The name of the state machine to inject the graph reference under. In almost all cases, it doesn't matter which state machine it is injected under as long as it exists. Usually, the easiest state machine to find is the root level machine, which is `#0340` for humans.

### **character_file** 
The name of the character hkx, which is where animations are registered. Some projects share the same behavior hkx but have their own character hkx, so there may be more than one character file to inject into (as is the case for `defaultmale` and `defaultfemale`)

### **behavior_xml** 
The actual behavior hkx files that have been unpacked and are now in readable xml format with the `.xml` extension. There can be multiple xml files under the same folder if they all need to be injected under the same state machine.

## Cheatsheet

Here are the behavior, character, and root state machine info for all the vanilla Skyrim projects, to save users the trouble of finding it on their own.


|                   | Project Name                  | Main Behavior Name | Character File    | Root State Machine Name | 
| --------------    | ------------                  | ------------------ | ----------------- | ----------------------- |
| Flame Atronach    | atronachflame                 |                    |                   |                         | 
| Frost Atronach    | atronachfrostproject          |                    |                   |                         | 
| Storm Atronach    | atronachstormproject          |                    |                   |                         | 
| Bear              | bearproject                   |                    |                   |                         | 
| Dog               | dogproject                    |                    |                   |                         | 
| Wolf              | wolfproject                   |                    |                   |                         |
| Female Human      | defaultfemale                 |                    |                   |                         | 
| Male Human        | defaultmale                   |                    |                   |                         | 
| First Person      | firstperson                   |                    |                   |                         | 
| Chaurus           | chaurusproject                |                    |                   |                         | 
| Highland Cow      | highlandcowproject            |                    |                   |                         | 
| Deer              | deerproject                   |                    |                   |                         | 
| Dragon            | dragonproject                 |                    |                   |                         | 
| Dragon Priest     | dragon_priest                 |                    |                   |                         | 
| Draugr            | draugrproject                 |                    |                   |                         | 
| Skeleton          | draugrskeletonproject         |                    |                   |                         | 
| Dwarven Sphere    | spherecenturion               |                    |                   |                         | 
| Dwarven Spider    | dwarvenspidercenturionproject |                    |                   |                         | 
| Dwarven Centurion | steamproject                  |                    |                   |                         | 
| Falmer            | falmerproject                 |                    |                   |                         | 
| Frostbite Spider  | frostbitespiderproject        |                    |                   |                         | 
| Giant             | giantproject                  |                    |                   |                         | 
| Goat              | goatproject                   |                    |                   |                         | 
| Hagraven          | hagravenproject               |                    |                   |                         | 
| Horker            | horkerproject                 |                    |                   |                         | 
| Horse             | horseproject                  |                    |                   |                         | 
| Ice Wraith        | icewraithproject              |                    |                   |                         | 
| Mammoth           | mammothproject                |                    |                   |                         | 
| Mudcrab           | mudcrabproject                |                    |                   |                         | 
| Sabre Cat         | sabrecatproject               |                    |                   |                         | 
| Skeever           | skeeverproject                |                    |                   |                         | 
| Slaughterfish     | slaughterfishproject          |                    |                   |                         | 
| Spriggan          | spriggan                      |                    |                   |                         | 
| Troll             | trollproject                  |                    |                   |                         | 
| Vampire Lord      | vampirelord                   |                    |                   |                         | 
| Werewolf Beast    | werewolfbeastproject          |                    |                   |                         | 
| Wisp              | wispproject                   |                    |                   |                         | 
| Witchlight        | witchlightproject             |                    |                   |                         | 
| Chicken           | chickenproject                |                    |                   |                         | 
| Hare              | hareproject                   |                    |                   |                         | 

