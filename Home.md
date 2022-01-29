# Gameplay

The game is an old-school, first-person, 3D shooter with bilboarded entities in which a player will have to survive waves of robots by extracting their power and distributing it amongst a range of devices that fight for them. 

## Core Loop and Goal

* The player will have to survive for as long as possible in a mall filled with enemies by extracting the energy from the waves of small robots and distributing the energy to different helpful devices such as following mechs and wall lasers.
* The player themselves cannot damage the enemies directly, they can only remove their power. The devices found around the level can be charged up to attack enemies with the power stolen from the enemies.
* Each round will have an increasing number of enemies that will also have more health/power over the duration of the game.
* When an enemy comes in contact with the player they will take damage, once they have lost all of their health the run is over.
* The aim for the player is to get to the highest possible round.

## Controls

* WASD will be the main controls for moving the player forward, back, left and right and the mouse will be the main controls for looking around and interacting with the world.
* Right click will be used to absorb the energy from the targeted device, meanwhile the left click will be used to give energy to a device. 
* If the player is at full charge on their battery pack, pressing the Spacebar will drain all local enemies of their power and divide the charged battery between local devices.
* Esc pauses the game and allows the player to quit a run

## Map

* The map will be a large mall with closed off shops and corridors that the player can spend energy to open for a period of time.
* There will be multiple floors that can only be accessed by powering an escalator/lift
* Corridor doors will open up more of the mall for the player, shop doors will open specific shops that will contain devices such as mechs or turrets to help defend the player.

## Friendly Devices
Friendly devices can help the player by either fighting enemies or providing power-ups to the player.
### Fighting Devices:
* Mechs - Follow the player and shoot at enemies (require lots of power to run)
* Wall Laster - Fires a laser beam directly in front of itself
* Static Turrets - Shoots at enemies without moving
* Static distractions - either an alarm or something that enemies change target to
### Power-up devices (these will be in the form of vending machines(static objects that dispense an objects when they have reached their power threshold)):
* Health Drop - Increase current health by a set amount
* Increased power transfer - Increase speed of energy transfer for an amount of time
* Increased movement Speed - Increase the speed of movement of the player for a short amount of time.
* Extra Battery Pack - Increase held battery storage (this will have to be tested on whether this is forever or temporary)
## Evil Devices
* Evil devices will just be the enemies that will be attacking the player throughout the game. They will pathfind to the player using nav-meshes and will have different behaviours for attacking based on their type of enemy.
* Enemies have a set amount of energy on spawn that can be drained by the player. When they are all out of energy they enter a “Charging” state where they will sit, be immune to any “juicing” from the player and charge up to full health. Once they reach full health they will enter a “Supercharged” state in which they will move faster and be immune to “juicing” for a few seconds.
### The enemy types are:
* AA battery, standard enemy that walks towards the player and deals damage by colliding with the player
* D battery, slower enemy that gets a certain distance from the player then proceeds to fire a projectile at the player
# UI/Menus
## Start Screen
* The start screen will be 2 buttons that will say start game and quit with the logo of the game at the top
* The background will be a panning shot of the spawn point for the game 
## On-Screen UI
* The UI will be similar to doom with a banner across the bottom of the screen that will hold all of the information for the player along with information for the device currently hovered/attached to
* The UI will also have a billboarded weapon in the middle of the screen, similar to Dooms weapons. This will need to sway with movement and change state based on whether it is juicing or powering   
* The edges of the screen should flash red when the player is taking damage 
# Art and Assets
## 2D Art
### Level assets:
* Tiled flooring for Mall Lobbies (Priority)
* Carpet texture for inside shops (Priority)
* Mall wall (Priority)
* 2 different shelf designs with indistinguishable products on
* Shop front (one for starters but multiple if we have time) without shop name
* 2/3 shop names (can be more but once again it’s mainly set dressing)
* Shutter doors (one in the muted background colour palette and one in the vending machine colours) (Priority)
* Escalator “texture”  
### Enemies (red/maroon/dark purples):
* AA Battery (Priority)
* Battery cut in half to show it’s dead
* D Battery (need to think about the perspective for this one)
* 4/5 anime faces, really simple black eyes and mouth expressions to describe the states of the enemies and friendly units. These would be: Happy, Evil Happy, “I’m attacking now!”, “Oof owwie I’m taking damage”, and “uwu I’m out of battery and need to charge” (Priority)
* Some sort of bolt of lightning or spark that the enemies will fire at the player
### Friendly devices (Green/Yellow):
* Metal panelling for mechs and turrets (Priority)
* Simple tank tracks that we can add to the mobile devices 
* Barrels that we can put on the end of the gun
* A muzzle flash 3 frames
* Explosion to transition to dead battery
### Vending machines (Blue):
* Design for the front of each of the machines
#### 4 different icons, one for each of the machines: (Priority)
* Health Drop
* Increased power transfer
* Increased movement Speed
* Extra Battery Pack
* Canned drink which is the powerup (Priority)
## UI:
* Logo for the game (need a name first)
* Tesla coil weapon (need 3 designs, one for each state of idle, juicing and charging) (Priority)
* Bottom banner design for dividing the player information (health, charge, powerups?, hovered device details (such as name, status, health, charge, maybe a little window for the devices expression)
* Static when a device is being charged/juiced
* The word charging and lines coming out of it, I don’t really know how to explain this other than Bastions charging effect
## Particle Effects
* Electricity to object charging
* Electricity from object charging
* s
* Sparks when players are going fast
* Confetti for win screen

Music and Sounds
