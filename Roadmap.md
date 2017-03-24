# Roadmap #

## ~~Version 0.1~~ ##

* ~~Physic engine~~
* ~~Sound engine~~
* ~~Graphic engine~~
* ~~Rendering text engine~~
* ~~Player + enemies + missiles~~
* ~~User's event~~
* ~~Collision~~
* ~~Moving + entities' death~~
* ~~Clean dead missiles + enemies + player~~
* ~~Display all sprites~~
* ~~Create a configuration file (width, height, fullscreen choice, ...)~~

## ~~Version 0.2~~ ##

* ~~Integrate other missiles types (classic shoot, rocket, laser, bomb)~~
* ~~Integrate the critical rate into the player damages calculation~~
* ~~Enemies can shoot (add patterns)~~
* ~~Background scrolling~~
* ~~Create a scoring system~~
* ~~HUD (health point, bombs available, rockets)~~
* ~~Integrate a full SDL 2 support~~
* ~~Create a Linux version of the game~~
* ~~Integrate new items and their effects (Health, Shield, Rocket bonus, Bomb bonus, Laser bonus)~~

## ~~Version 0.3~~ ##

* ~~Rebuild the game engine using LunatiX Engine 0.5~~
* ~~Refactor the speed structure to LX_Vector2D~~
* ~~Integrate the shield visual effect on the player~~
* ~~Integrate the particle into the rocket instance~~
* ~~Improve the assets management~~
* ~~Create a level file (1 file = 1 level)~~
* ~~Create a queue~~
* ~~Improve the pattern of ennemies~~
* ~~Create the first boss~~
* ~~Improve the gameplay of the keyboard~~

## ~~Version 0.4~~ ##

This version will have an XML configuration,
a new level, and the rank system.

* ~~Integrate new modifications from LunatiX Engine 0.6~~
* ~~Store the path to the main assets in a XML file~~
* ~~Create a new item~~
* ~~TinyXML2 integration~~
* ~~Alarm sound and boss music~~
* ~~Result screen~~
* ~~Build level 1~~
* ~~Implement the Mega bullet~~
* ~~Integrate the rank system~~
* ~~Refactored the source code. This is nasty!~~

## Version 0.5 ##

### Source code ###

* ~~Modern C++ code (C++ 11)~~
* ~~Clean the source code~~
* ~~Modify the Game class. It is too big~~
* ~~Rebuild the resource management~~
* ~~Modify the XML file and the XML reader to integrate the support of basic sounds~~


### Engine ###

* Update the library (LunatiX) to v0.10.0 → tx—v0.4.5
* ~~Create a class that stores the id of the window~~

### Game ###

* ~~Title screen~~
* ~~Menu (Play, Option, Quit)~~
* Option menu:
 * Gamepad command
 * ~~Sound volume~~
 * ~~fullscreen mode~~
* 3 levels — level 2 done
* ~~Refactoring of some enemy patterns~~
* ~~Update and improve the game system~~
* ~~HUD update (information about the boss)~~
* More animation of entities explosion (player?, enemies, ~~boss~~)
* More sound


## Version 0.6 (DRAFT) ##

* 4 levels

### Game ###

* 4 levels
* _Experimental_: combo system (scoring)


## Final goal : version 1.0 ##

* Complete gamepad integration
* ~~Giga bullet~~(OK, but is that useful?) and Tera bullet
* Include other enemy types (add new pattern for each new kind of enemy)
* Build various levels (6 levels); status: 2/6 level(s)
* Credits
* Localization
* Mac OS version

## Important features ##

 * ~~Integrate different weapons~~
 * ~~Allow moding on the player assets and the level music~~ (It cannot be possible, but )
 * Bullet patterns (~~Shot on target~~, ~~Circle Bullet~~,...)
 * Tutorial?
 * New game+

## Other possibles features ##

* ~~Scoring~~ (OK) and survival mode
* In solo mode, choose the device to play (keyboard or gamepad)
