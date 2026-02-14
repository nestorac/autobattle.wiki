[[Artificial Intelligence description](https://chatgpt.com/c/AI-algorythm)](AI-algorythm)

The objective of the game has changed. The goal is to create an addictive strategy game for Android, which implies short matches and simple graphics. It must be playable with a touchscreen or with a controller. Should the grid be hexagonal, or is it better to allow units to be positioned with complete freedom? The idea is that you choose units that cost a certain number of points, place them on the map, press Start, and the AI resolves the combat.

For next session, design the foundations of the game.

Define the character stats. Three types of characters: infantry, archers, and cavalry.

Define game parameters that can be modified by the player. Health, defense, damage, speed, etc.

Add scenery. Characters can hide.

Add terrain: mountains, lakes, rivers, forests, desert… which affect unit behavior.

Units have a vision range; they can only see within it.

Design a simple, very simple AI that is realistic.

For example, if a unit is alone and sees five enemies approaching, it should flee and hide.

Characters communicate with each other. They have several states (attack, flee, regroup).

IMPORTANT: Define how the human player can intervene (for example, by controlling a single unit of their choice, FIFA-style).

Design work plan and workflow.

# Roadmap

Contribute

* Contribute to other games in Godot.
* Contribute to Godot plugins.
* Contribute to the Godot forum.
* Later on: contribute to Godot itself.

## July 28, 2023

* ~~Add a random value to attacks~~
* ~~Integrate stat variables into the warrior code~~
* Implement pathfinding
* Triple the warrior class to define infantry, cavalry, and archers. *Adding archers is still pending; I can do it myself.*
* Inherit everything from warrior in the three classes