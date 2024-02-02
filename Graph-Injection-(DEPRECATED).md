# Overview (DEPRECATED)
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
The name of the state machine to inject the graph reference under. In almost all cases, it doesn't matter which state machine it is injected under as long as it exists. Usually, the easiest state machine to find is the root behavior machine, which is `#0340` for humans.

### **character_file** 
The name of the character hkx, which is where animations are registered. Some projects share the same behavior hkx but have their own character hkx, so there may be more than one character file to inject into (as is the case for `defaultmale` and `defaultfemale`). Alternatively, an indirect identifier can be used.

### **behavior_xml** 
The actual behavior hkx files that have been unpacked and are now in readable xml format with the `.xml` extension. There can be multiple xml files under the same folder if they all need to be injected under the same state machine.

## Automation

Graph injection can be automated with this [python script](https://gist.github.com/Monitor144hz/d8bf1efa1781bf157794ee7d8858aed3). Note however, that it requires some setup to work.

Place the script and [hkxcmd.exe](https://www.nexusmods.com/skyrim/mods/1797) into the mod folder, and run it. Hkx files must either be unpacked xml beside the python script or must be in LE format in their respective behavior folder. 

FNIS for both LE and SE generate debug xml files for animlists in `..\GenerateFNIS_for_Modders\temporary_logs`. If these are available, place these beside the python script and it won't have to work with unpacking LE files, so the script can be run in the SE mod folder directly.

The generated patch is compatible with Pandora Engine for SSE regardless of if the hkx files were in LE or xml. Hkxconv option is not available because it is inconsistent and sometimes cannot convert SE FNIS files.

## Cheatsheet

Unfortunately the naming conventions for these files are all over the place and there are typos so it's not possible to guess the names directly.

Here are the behavior, character, and root state machine info for all the vanilla Skyrim projects, to save users the trouble of finding it on their own. These are exactly as named in the original files, which includes misspellings.


| **In-Game Name**      | **Project Name**                  | **Main Behavior Name**      |     **Character File**         | **Root State Machine Name** | 
| --------------    | ------------                  | ------------------      | -----------------          | ----------------------- |
| Flame Atronach    | atronachflame                 | atronachflamebehavior   |   atronachflame            |         #0414           | 
| Frost Atronach    | atronachfrostproject          | atronachfrostbehavior   |   atronachfrostcharacter   |         #0439           | 
| Storm Atronach    | atronachstormproject          | atronachstormbehavior   |   atronachstormcharacter   |         #0369           | 
| Bear              | bearproject                   | bearbehavior            |   bearcharacter            |         #0151           | 
| Dog               | dogproject                    | dogbehavior             |   dog                      |         #0144           | 
| Wolf              | wolfproject                   | wolfbehavior            |   wolf                     |         #0169           |
| Female Human      | defaultfemale                 | 0_master                |   defaultfemale            |         #0340           | 
| Male Human        | defaultmale                   | 0_master                |   defaultmale              |         #0340           | 
| First Person      | firstperson                   | firstperson             |   firstperson              |         #0167           | 
| Chaurus           | chaurusproject                | chaurusbehavior         |   chaurus                  |         #0495           | 
| Cow               | highlandcowproject            | h-cowbehavior           |   h_cowcharater            |         #0152           | 
| Deer              | deerproject                   | deerbehavior            |   deercharater             |         #0145           | 
| Dragon            | dragonproject                 | dragonbehavior          |   dragontest               |         #1610           | 
| Dragon Priest     | dragon_priest                 | dragon_priest           |   dragon_priest            |         #0758           | 
| Draugr            | draugrproject                 | draugrbehavior          |   draugr                   |         #1998           | 
| Skeleton          | draugrskeletonproject         | draugrbehavior          |   draugr_skeleton          |         #1998           | 
| Dwarven Sphere    | spherecenturion               | scbehavior              |   spherecenturion          |         #0780           | 
| Dwarven Spider    | dwarvenspidercenturionproject | dwarvenspiderbehavior   |   dwarvenspidercenturion   |         #0394           | 
| Dwarven Centurion | steamproject                  | steambehavior           |   dwarvensteam             |         #0538           | 
| Falmer            | falmerproject                 | falmerbehavior          |   falmer                   |         #1294           | 
| Frostbite Spider  | frostbitespiderproject        | frostbitespiderbehavior |   frostbitespidercharacter |         #0402           | 
| Giant             | giantproject                  | giantbehavior           |   giantcharacter           |         #0795           | 
| Goat              | goatproject                   | goatbehavior            |   goatcharater             |         #0140           | 
| Hagraven          | hagravenproject               | hagravenbehavior        |   hagravencharacter        |         #0634           | 
| Horker            | horkerproject                 | horkerbehavior          |   horker                   |         #0161           | 
| Horse             | horseproject                  | horsebehavior           |   horse                    |         #0493           | 
| Ice Wraith        | icewraithproject              | icewraithbehavior       |   icewraithcharacter       |         #0262           | 
| Mammoth           | mammothproject                | mammothbehavior         |   mammothcharacter         |         #0155           | 
| Mudcrab           | mudcrabproject                | mudcrabbehavior         |   mudcrabcharacter         |         #0481           | 
| Sabre Cat         | sabrecatproject               | sabrecatbehavior        |   sabrecat                 |         #0140           | 
| Skeever           | skeeverproject                | skeeverbehavior         |   skeevercharacter         |         #0132           | 
| Slaughterfish     | slaughterfishproject          | slaughterfishbehavior   |   slaughterfish            |         #0128           | 
| Spriggan          | spriggan                      | sprigganbehavior        |   spriggan                 |         #0610           | 
| Troll             | trollproject                  | trollbehavior           |   troll                    |         #0708           | 
| Vampire Lord      | vampirelord                   | vampirelord             |   vampirelord              |         #1114           | 
| Werewolf Beast    | werewolfbeastproject          | werewolfbehavior        |   werewolf                 |         #1207           | 
| Wisp              | wispproject                   | wispbehavior            |   wispcharacter            |         #0410           | 
| Witchlight        | witchlightproject             | witchlightbehavior      |   witchlightcharacter      |         #0152           | 
| Chicken           | chickenproject                | chickenbehavior         |   chickencharater          |         #0322           | 
| Hare              | hareproject                   | harebehavior            |   harecharater             |         #0297           | 
| Chaurus Flyer     | chaurusflyer                  | chaurusflyerbehavior    |   chaurusflyercharacter    |         #0402           |
| Vampire Brute     | vampirebruteproject           | vampirebrutebehavior    |   vampirebrutecharacter    |         #0502           |
| Lurker            | benthiclurkerproject          | benthiclurkerbehavior   |   benthiclurkercharacter   |         #0708           | 
| Bristleback       | boarriekling                  | boarbehavior            |   boar                     |         #0548           |
| Dwarven Ballista  | ballistacenturion             | bcbehavior              |   ballistacenturion        |         #0475           |
| Seeker            | hmdaedra                      | hmdaedra                |   hmdaedracharacter        |         #0490           |
| Netch             | netchproject                  | netchbehavior           |   netchcharacter           |         #0279           |
| Riekling          | rieklingproject               | rieklingbehavior        |   rieklingcharacter        |         #0730           |
| Ash Hopper        | scribproject                  | scribbehavior           |   scrib                    |         #0578           |
