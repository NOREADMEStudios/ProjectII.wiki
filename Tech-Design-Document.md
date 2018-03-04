|[Download the songs](https://drive.google.com/open?id=13KsB_sFa3MjsxP7sSr_tzH3Wq-3_i92f "Music")|
[Download the effects](https://drive.google.com/open?id=1nJF_51nu72gfRID6fz-NPchLljVqrX2S "Effects")
| --- | --- |

**Introduction:**
>
> Mystara Arena is a multiplayer side scroller beat-em-up in a 2.5D perspective with PvP and PvE modes. The player can choose between a series of characters to either face other players in local multiplayer or play along their side facing waves of enemies.
The goal of the document is to streamline the development of the game, while keeping the nuances and detail on the procedures as much as possible.

***

**Technical Goals:**

> * 2D tile-based rendering with parallax layers
> * Sprite animations with dynamic collisions
> * Dynamic interface
> * Combo-based inputs & controls
> * Collision system accounting for 2.5D depth
> * Inventory and items
> * Multiplayer controls
> * Responsive combat

***

**Code style:**
Variables:
The names will have to represent what they are in the fewer words possible, always priming understandment above length.
Class variables will be declared in their own header file.
Variables will be named all in lowercase.
Private member variables’ names will start with an underscore (‘_’)
If a variable has a composite name, the type should be written before the specifier, ex: “animationRunning”.
Global variables should be avoided except in exceptional cases.


**Classes & Structs:**
Module classes will be named in lowercase except for first letter in upper case.
Will be declared in their own header file (“*Class.h*”) if they are used by other classes or functions outside of their declaration file.
Member functions will need to be implemented in a separate source file (“Class.cpp”) which should have their header file included at the top.


Function declaration:
Functions’ names will always start in uppercase and use “Camel case” notation (“FunctionName()”).
Function parameters should be named following similar criteria to regular variable names.
Function parameters should be declared in an order that allows default value parameters to be present, this means that parameters more akin to be left in their default value should be declared last.

Function implementation:
Functions declared in a header (“.h”) file will be implemented in a source (“.cpp”) file of the same name, and its parameters must have the same name as in the declaration.

Pre-compiler operations:
Defined macros will be named all in upper case.
Always declared on the top of the code file.

Loops:
Most of the time we will using “for” or “while” for the loops. Unless it’s needed the concrete utility for the “do…while” or recursive functions, but in general should not be used.

Enumerators:
The enumerators will be written in uppercase and in the case that are compound words, will be separated by an underscore (‘_’).
(ATTACK_RIGHT)

Curly Braces “{ }”:
The opening bracket “{” will be on the same line of the statement, while the “}” will be at the end in a separate line. 
	
Semicolon “;” :
Will be always at the same line of the statement, at the end.








Resources:
External resources (not code files) must be stored in a shared folder in the cloud (Google Drive for example), stored and separated by department (Art, sound, animations). Each file must have its version appended at the end of the filename. Additionally, there must be a project directory in which all finalized assets will be stored following the project structure:
Assets
Textures
Characters
Enemies
Scenery
Audio
Bg Music
Sound Fx
Animations
	


Target hardware:
Win64 (x64_86 architecture) 
RAM: 8.00 GB
Processor: Intel Core i7-3770 3.4GHz
Graphic Card: NVIDIA Quadro 600 1GB DDR3



Performance budgets:
Target frame rate: 60 FPS 
Frame Time: ~16.6 ms
- Render: ~10 ms
- Logic: ~6 ms
Scene load: ~2000ms (once every scene change)

Inside logic it is included pathfinding, GUI management, collisions...







External libraries:
	SDL2 (with SDL_mix and SDL_image): 
https://www.libsdl.org/
https://www.libsdl.org/projects/SDL_mixer/
https://www.libsdl.org/projects/SDL_image/

	PugiXML
https://pugixml.org/

	STL
https://msdn.microsoft.com/en-us/library/cscc687y.aspx

	

Branching policy:
4 Branches + Features:
Master: Can only be manipulated by QA, merging all the progress done in the develop branch to create a new version. It should only mark stable versions.
Release: Can only be manipulated by QA, used to merge all the progress done in the Develop branch to create a release. Should be be used to create releases from stable versions from Master. On this branch intensive pre-release testing should be made and iterated on.
Develop: Only can access it the coders. This will be the ongoing development branch, changes in this branch may not be definitive and are subject to change.
Hotfix: 

Each new feature will be developed in its own branch until it is finished and passes the QA verification.
No change should be committed to the development branch without it being tested beforehand.
Every time a member of the team (not in the code team) wants to insert or change code, he needs to make a pull request in order for it to be checked by the coders.







Version list:
Pre-Alpha (Vertical Slice) v0.0.1: Should include a playable character with at least basic movement and animations, working camera and rendering, collision system fully implemented and basic UI.
Alpha v0.1: Working multiplayer, controller support, and basic enemies for the PvE and PvP modes, fully implemented UI, albeit not finished.
Gold v1.0: All features of the game finished and working and as bug-free as possible.

Minor changes to the game, such as new features and or fixes, will signify a change in the sub-version part of the nomenclature (“.x”), while greater changes and or defined versions of the game will result in a change in the version number (“x.”).
	Each sub-version may have its own sub-versions.
Hotfixes, minor changes to finalized features, and provisional changes will be marked with a lowercase letter at the end (“vx.xa”).



Build delivery method:
The QA lead will be in charge of taking the build compiled by the auto-compiler software, taking the executable and the necessary files and assets located at “./Game/” and placing them in a folder called “Mystara Arena” and zipping it ready for release.
The package name should be “Mystara Arena vx”, where x is the version, and should be uploaded to the github page of the repository as a release.


Listed bellow the songs used in each level:

**Stage 1**
“Prologue” and “Departure”.

**Stage 2**
“Book of Adventure” and “Fight in the Village of Trintan”.

**Stage 3**
“Go Down River Vesuvia”, “Surprise Attack”, “Sprite Theme” and “In a most dangerous situation” are used in stage 3 when pickin the option of the River Vesuvia and “The heavy tank, Jaggernaut” in the homonymous option.

**Stage 4**
“Fight Against Shadow Elf”, “An Inverterete Enemy”, Tel’Arin”, “Chain of the Destiny,Tel’Eron”,”Tranquility”.

**Stage 5**
“What sleeps in the Abyss” and “Wooden Bridges”.

**Stage 6**
“Prison of Difficulties” and “True Aspect of a Nightmare”.

**Stage 7**
“To the Dark Lord” 

**Stage 8**
“Forest Maze”, “Forest of Illusion”, “Paschal”.

**Stage 9**
“The lost World” used in the three posible options for this stage. 

**Stage 10**
“Palladium of the Wing”, “Fight in a Spiral”, “Fatal Fight” and “Epilogue”.


The effetcs in the game include hit sounds, swords, explosions, movement sounds, screams of various creatures, dialogues, shootings, laughs, sounds of doors opening, splashes and others. 


| [General Analysis](https://github.com/NOREADMEStudios/ProjectII/wiki/General-analysis "General Analysis")        | [Home](https://github.com/NOREADMEStudios/ProjectII/wiki "Home")           | [Art Bible](https://github.com/NOREADMEStudios/ProjectII/wiki/Art-Bible "Art Bible")  |[UI](https://github.com/NOREADMEStudios/ProjectII/wiki/User-Interface "User Interface")
| --- | --- | --- | --- |
