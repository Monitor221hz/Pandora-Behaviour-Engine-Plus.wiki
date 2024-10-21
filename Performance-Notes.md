# Overview

Pandora Behavior Engine is described as "fast" by users because of a variety of factors. It's not magic, nor are there any big shortcuts being taken that detract from the quality of the output for the sake of speed.

This article explains the reasoning behind Pandora's design and how it contributes to the appearance of running "faster" than other engines. 

## Preloading: Moving the Finish Line Closer

Pandora preloads all the behaviour project data that it needs in the background, as soon as the program is opened. 

Why? Because it's reasonable to make the assumption that if the program is open, than the user intends to run the engine after changing the active behavior mods list. Therefore, the engine preloads in the time that the user is selecting their patches. This can shave anywhere from a few seconds to half a minute of time that the user needs to wait after launching the engine, depending on the hardware and number of behavior projects present.

If the launch button is clicked before preloading finishes, the engine waits for the preloading to finish, in which case this design doesn't do anything for performance.

## Mapping: The Bare Minimum

Behavior trees are huge finite state automata that can't be fully mapped without a large processing overhead. Moreover, the engine doesn't know which parts of the tree will be changed or which parts will stay unused. Therefore, what the engine does in the preloading phase is do a "shallow" map; in other words, the name of all the nodes of the tree and a reference to those nodes are preserved.

Then, when a specific node needs to be changed, the engine first looks up the name of the target node, then pops the node to the xml layer where its parameters can be mapped.