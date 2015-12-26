Welcome to the Beaconz wiki!

# Overview: 

Beaconz is a minecraft mod that adds area control and capture point features to default minecraft.  It's based on Spigot 1.8.8 and runs server side with the vanilla client requirement. This is the development page for the Beaconz mod. 

[Known Bugs](https://github.com/tastybento/beaconz/issues)

# Planned Releases:

Beaconz is planning two release versions, a mini-game designed for fast paced play on mini-game servers, and a massive multiplayer mod designed to add area control features to multiplayer servers and add structured conflict between teams. 

## [Minigame](Minigame):

The Beaconz Minigame is played on a small map with a locked world border. Players all join at the same time and the game is over when a victory condition is reached. 

## [Long Game](Longgame): 

The Beaconz long game is designed to add extra functionality and reasons for conflict between warring teams on large multiplayer servers.  There is typically no victory condition in this mode, just score-keeping. 

# Game Play: 

Players join the Beaconz world and are assigned to the smallest team. Players are given a starting kit and spawned at their team spawn point. Players run through the world and capture unowned or enemy-held beacons by clearing around a beacon and finally breaking the block on top of the beacon. Unowned beacons have an obsidian capstone, owned beacons have stained glass. Once a beacon is captured, it can be linked to another captured beacon, extended or defended. Beacons captured by any team can also be mined to obtain goodies. Linking three beacons in a triangle will create an area of control for the team and give the team a score for area of the triangle.

## Linking Beacons
There are two ways to link beacons: one is to use a beacon map and experience, the other requires two team members. It is possible for an admin to choose their method (right now) via config settings.

### Long Game Linking
A player uses a beacon map and experience points to link beacons. After obtaining a beacon map (see below) the player takes the map to the beacon to be linked and hits the beacon. If the player has sufficient experience points, the beacons will be linked and the map and experience points consumed.

### Mini Game Linking
To link to another beacon, players of the same team must stand on each beacon's stained glass. It's possible to link more than one beacon at a time. Links can only be made if the link does not cross an enemy link. If three beacons link together to form a triangle the team will receive a score equal to the area of the triangle in blocks and receive potion benefits when in the triangle. Conversely enemies will receive negative potion effects. Triangles can overlap, and for every overlap, the potion effects become stronger, both positive and negative. Details can be read [here](https://github.com/tastybento/beaconz/wiki/Triangle-Effects).

## Extending beacons
The initial beacon base is an indestructible set of 3x3 diamond blocks. The base can be extended by players in any direction at the same level as the base by placing emerald blocks. Once placed, they become permanent parts of the beacon and cannot be removed, so be careful where they are placed! Emerald blocks can be obtained by mining enemy beacons or by mining or villager trading.

## Capturing Beacons
To capture a beacon, all the blocks above the diamond or emerald base blocks must first be cleared. Blocks must be cleared in height order, with the highest block (or liquid!) removed first and the higher the block is, the higher the attacker's experience level must be to even attempt the attack. Once all blocks and liquids are removed, the beacon can be rendered unowned by breaking the capstone glass (if it was owned by another team) and then mining the obsidian block to capture the beacon. 

## Defending and capturing beacons
Teams that have captured a beacon can and should place blocks around it to defend it. 

Defense blocks can be placed up to a height of 8 blocks around the beacon. Placing blocks above the first level of block height requires ascending levels of player experience. It is not required to have blocks at all heights, so for example, a team could place a ring of obsidian around the beacon 8 blocks above the base, and have nothing underneath. Liquids (static or flowing) count as occupying the defense space and must be cleared before the beacon can be captured. Defense blocks can be any block and it is encouraged to build both passive and active (traps!) defenses. 

## Mining beacons
Once a beacon is captured, the based can be mined by players breaking the base blocks. Mining a beacon costs experience points. Mining will not break the base, but will yield random "goodies" for the player. Occasionally, the beacon will run out of goodies and enter a cool down period during which attempts and mining will result in mining fatigue or other negative effects. Enemy beacons can yield different and potentially more valuable goodies to your own team's beacons.

## [Configuration](Configuration)