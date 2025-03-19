# Overview
This page has a list of all of the commands, what they do, and what their arguments are.

## Automation Commands
***
- `/utils autoattack` - Toggles automatic attacking on mobs that you are looking at (respecting the attack cooldown).
- `/utils autofish` - Toggles an autofishing feature that begins after you cast into water.
- `/utils autorefill` - Toggles automatic hotbar refilling when running out of an item.
- `/utils autoreplant` - Toggles replanting by right clicking a crop while holding the seeds.
- `/utils autorocket` - Toggles an autonomous system for using firework rockets with an elytra.
- `/utils autosprint` - Toggles automatic sprinting when you move forward.
- `/utils autotool` - Toggles a feature that automatically switches to the best tool when you start breaking a block.
- `/utils fastplace` - Toggles fast block placing when holding down right click (once per tick).

## Utility Commands
***
- `/utils afkoptimize` - Mutes sound and reduces FPS to 10 for afking at farms. Reverts to your original settings by running it again.
- `/utils breadcrumbs` - Toggles the creation of a particle trail behind you that can help you find the way back.
- `/utils cameralock` - Locks/Unlocks the camera position. Useful for afking and `/utils travelangle (x) (z)`.
- `/utils coordinateoverlay` - Toggles a coordinate display above your hotbar.
- `/utils deathlocation` - Displays your latest death location in the world.
- `/utils nightvision` - Toggles the nightvision effect clientside, allowing you to see in the dark.
- `/utils nofog` - Toggles Minecraft fog effects.
- `/utils stormpause` - Pauses singleplayer Minecraft when it starts storming to preserve storm duration.

## Information Commands
***
- `/utils clock` - Displays current ingame day and time in a 24-hour clock format.
- `/utils enchantinfo (enchantment)` - Returns the following information about the specified enchantment.
  - Applicable items
  - Max Level
  - Description
  - Conflicts (Ex: Mending & Infinity)
- `/utils expinfo` - Returns information about your experience level.
- `/utils inventory info` - Lists all items in your inventory by quantity (descending).
- `/utils jobblocks` - Lists all of the villager profession blocks and their matching job.
- `/utils pickupnotifier` - Toggles notifications for item pickups and drops.
- `/utils statistics` - Toggles session statistics displayed on the pause menu (currently only in Singleplayer).

## Fun Commands
***
- `/utils coinflip` - Returns 'Heads!' or 'Tails!' at 50/50 odds.
- `/utils jukebox (disc)` - Plays the specified disc. Running `/utils jukebox stop` will stop the playback.

## Math Commands
***
- `/utils calculate (expression)` - Evaluates the expression using [exp4j](https://github.com/fasseg/exp4j) and returns the result. Variables supported:
  - `s = 64` (stack)
  - `S = 1,728` (shulker)
  - `ans = previous result` (answer)
  - Not enough? ModMenu supports adding up to five custom variables or you can request new ones!
- `/utils calculatorvariables` - Lists all built-in and custom variables that are usable in the calculator.
- `/utils mynethercoords` - Divides your current coordinates by 8 (to convert them to the nether location) and returns them.
- `/utils myoverworldcoords` - Multiplies your current coordinates by 8 (to convert them to the overworld location) and returns them.
- `/utils randomdecimal (min) (max) (places)` - Generates a random float between the min and max values. Automatically rounds to two decimal places if no places value is specified.
- `/utils randomnumber (min) (max)` - Generates a random integer between the min and max values.
- `/utils travelangle (x) (z)` - Calculates the optimal angle to travel at to reach the specified coordinates and sets the camera position accordingly.

## Misc Commands
***
- `/utils help` - Links to the [Wiki](https://github.com/NotchArrow/notcharrowutils/wiki/Commands).