Welcome to the Beaconz wiki!

# Overview: 

Beaconz is a minecraft mod that adds area control and capture point features to default minecraft.  It's based on Spigot 1.8.8 and runs server side with the vanilla client requirement. This is the development page for the Beaconz mod. 

[Known Bugs](Known Bugs)

# Game Play: 

Players join the Beaconz world and are assigned to the smallest team. Players are given a starting kit and spawned at their team spawn point. Players run through the world and capture unowned or enemy-held beacons by clearing around a beacon and finally breaking the block on top of the beacon. Unowned beacons have an obsidian capstone, owned beacons have stained glass. Once a beacon is captured, it can be linked to another captured beacon, extended or defended. Beacons captured by any team can also be hacked to obtain goodies.

## Linking Beacons
To link to another beacon, players of the same team must stand on each beacon's stained glass. It's possible to link more than one beacon at a time. Links can only be made if the link does not cross an enemy link. If three beacons link together to form a triangle the team will receive a score equal to the area of the triangle in blocks and receive potion benefits when in the triangle. Conversely enemies will receive negative potion effects. Triangles can overlap, and for every overlap, the potion effects become stronger, both positive and negative. Details can be read [here](https://github.com/tastybento/beaconz/wiki/Triangle-Effects).

## Extending beacons
The initial beacon base is an indestructible set of 3x3 diamond blocks. The base can be extended by players in any direction at the same level as the base by placing emerald blocks. Once placed, they become permanent parts of the beacon and cannot be removed, so be careful where they are placed! Emerald blocks can be obtained by enemy hacking beacons or via the usual Survival methods of mining or villager trading.

## Defending and capturing beacons
Players can place blocks around a beacon to defend it. If blocks are placed on the base blocks (Diamond or Emerald) they must be cleared by an opposing team before the beacon can be captured. Further, they must be cleared in height order, with the highest block (or liquid!) having to be removed first. Once all blocks and liquids are removed, the beacon can be rendered unowned by breaking the capstone. The capstone will become obsidian and available for capture by breaking the obsidian. Defense blocks can be placed up to a height of 8 blocks around the beacon. It is not required to have blocks at all heights, so for example, a team could place a ring of obsidian around the beacon 8 blocks above the base, and have nothing underneath. Liquids (static or flowing) count as occupying the defense space and must be cleared before the beacon can be captured. Defense blocks can be any block and it is encouraged to build both passive and active (traps!) defenses.

## Hacking beacons
Once a beacon is captured, it can be hacked by players breaking the base blocks. The blocks will not break, but if the hack is successful it will yield "goodies". If unsuccessful, it will spawn a endermite. The success/failure is random. Enemy beacons can yield different and potentially more valuable goodies to your own team's beacons. Once a beacon has yielded a goodie it will go into a cool down period during which a hack attempt will result in a negative potion effect (currently mining fatigue). The current cool down duration is 60 seconds. Goodies are usually hard-to-obtain blocks or items that will enable beacons to be defended.

# Planned Releases:

Beaconz is planning two release versions, a mini-game designed for fast paced play on mini-game servers, and a massive multiplayer mod designed to add area control features to multiplayer servers and add structured conflict between teams. 

## [Minigame](Minigame):

The Beaconz Minigame is played on a small map with a locked world border. Players all join at the same time and the game is over when a victory condition is reached. 

## [Long Game](Longgame): 

The Beaconz long game is designed to add extra functionality and reasons for conflict between warring factions on large multiplayer servers.  There is typically no victory condition in this mode, just score-keeping. 

## [Configuration](Configuration)