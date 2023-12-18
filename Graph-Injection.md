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
            │               FNIS_Example_Behavior.xml
            │
            ├───defaultfemale
            │   └───inject
            │           FNIS_Example_Behavior.xml
            │
            └───defaultmale
                └───inject
                        FNIS_Example_Behavior.xml
```
Note that the FNIS Behavior file must be an unpacked copy of the hkx found in the behaviors folder. 

Use hkxcmd to unpack 32-bit hkx files (recommended) and hkxconv to unpack 64-bit hkx files. Either way, the result will be parsed the same.

`info.ini` should contain these fields and the relevant information:
```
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
```
name=Flufy Fox Poser For Pandora
author=FlufyFox (patched by Monitor144hz)
site=https://www.nexusmods.com/skyrimspecialedition/mods/52338?tab=description
auto=null
```

That's all for injecting into the human process. For creatures, it gets a bit more involved.



