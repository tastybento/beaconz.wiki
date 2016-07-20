Welcome to the Beaconz wiki!

# Find Beaconz, Capture Beaconz, Link Beaconz!

# Overview: 

Beaconz is a Bukkit Minecraft plugin that adds adds area control and capture point features to default survival Minecraft.  

[Known Bugs](https://github.com/tastybento/beaconz/issues)

## Getting Started: 

To play Beaconz, download the plugin and install in the server's plugin folder. After restarting the server, a new world will be created along with a default Beaconz lobby area and the first game. To play, log in and type /beaconz (or /beacons if you don't like z's). From the lobby tap the sign and you will start the game.  

# Aim of the Game
The aim of the game is to accumulate more points than the other team(s). Admins can decide what points are, but the default is the area covered by triangles that the team members make by linking beaconz together. Other options are to just find the most beaconz, or create the most links. The game can end when a score is met, or run forever.

# Game Play: 

Players join the Beaconz world and are assigned to the smallest team. Players can be given a starting kit and start at a random position near a team-owned beacon, or just a random position if one does not exist. Players move through the world to capture beacons, link them together and make triangles to create areas of control for the team and give the team a score for area covered.

## Finding Beaconz
Beaconz are randomly found throughout the world, but are never completely underground. They can be covered by snow, or hidden under trees. They are never found in deep ocean, but are quite common on rivers.

## Capturing Unowned Beacon
Unowned beaconz are capped with an obsidian block. To capture one, all the blocks above the diamond base blocks must first be cleared. This includes tree leaves and anything overhanging the beacon base area. Once that is done, the player breaks the obsidian block and it becomes a stained glass of their team color. They are then rewarded with a beacon map that can be used to link to another beacon.

## Beacon Linking
A player uses a beacon map and experience points to link beacons. After obtaining a beacon map from one beacon the player takes the map to another beacon to be linked and hits the beacon. If the player has sufficient experience points and the beacon is within range, the beacons will be linked and the map and experience points consumed. Each beacon can have up to 6 links. 

Beaconz cannot be linked if they are over 500 blocks distant unless range extender blocks are added to either of the beaconz. Gold block adds 50 to the range, and diamond blocks add 200. Once placed, range extender blocks cannot be removed without them being destroyed, along with the longest link from the beacon, so place them with care.

## Making a triangle
When a player links three beaconz together into a triangle, it forms a area of control. The team obtains points for the new area covered. Overlapping area does not count towards the score, but it does increase the power of the triangle. The more overlapping the triangles are, the more powerful the triangle is. For friendly team players, the effects take the form of positive potion effects, like haste, jump, health regeneration and night vision, whereas for enemy players, the effects are negative potions, like hunger, blindness and wither. For high levels of coverage, a team can effectively prevent enemy players from entering completely without dying an horrible and gruesome death. Triangle effect details can be found [here](Triangle Effects)

## Defending Beaconz
Teams that have captured a beacon can and should place blocks around it to defend it. 

Defense blocks can be placed up to a height of 8 blocks around the beacon. Placing blocks above the first level of block height requires ascending levels of player experience. It is not required to have blocks at all heights, so, a team could place a ring of obsidian around the beacon 8 blocks above the base, and have nothing underneath. Liquids (static or flowing) count as occupying the defense space and must be cleared before the beacon can be captured. Defense blocks can be any block and it is encouraged to build both passive and active defenses. 

### Active Defenses - Dispenser Auto Turrets
Dispensers have a special function as auto-turrets and will fire arrow or fire charges at enemy players who move close to the beacon. Turrets will only fire at players that the dispenser face can see. Dispensers facing up or down have 360 degree target capability but are not as effective as directional dispensers. Ammo placed in the dispenser is not consumed by firing and is unlimited. Ammo cannot be stolen from dispensers by the enemy. The dispenser must be broken.

### Chests
Chests or other inventory blocks placed on defenses cannot be opened by enemy players.

## Capturing An Enemy Beacon
If the enemy has defended their beacon by placing blocks on the base, all blocks must be cleared in height order, with the highest block (or liquid!) removed first. The higher the block is, the higher the attacker's experience level must be to even attempt the attack. Once all blocks and liquids are removed, the beacon can be rendered unowned by breaking the capstone glass (if it was owned by another team) and then mining the obsidian block to capture the beacon.

## Mining enemy beacons
Enemy beacons can be mined by players breaking the base blocks. Mining a beacon costs experience points. Mining will not break the base, but will yield random "goodies" for the player. Occasionally, the beacon will run out of goodies and enter a cool down period during which attempts and mining will result in mining fatigue or other negative effects. Friendly beacons can also be mined but yield only beacon maps.

## Extending beacons
The initial beacon base is an indestructible set of 3x3 diamond blocks. The base can be extended by players in any direction at the same level as the base by placing emerald blocks adjacent to the base. Once placed, the blocks become permanent parts of the beacon and cannot be removed. Emerald blocks can be obtained by mining enemy beacons or crafted. Beaconz can be extended up to a distance of 8 blocks away from the beacon block. An extended beacon can be a formidable defense. Emerald blocks can be obtained from mining enemy beaconz or crafting/trading.

## [Configuration](Configuration)