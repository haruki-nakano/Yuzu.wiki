## Rubber duck wars
<img src="rubber-duck.jpg" width="240px">
<img src="rubber-duck2.jpg" width="240px">

### Objective
Defeat other duck on the stage by a water gun.

### Gameplay Mechanics
The game is player vs player battle game though the network.
The world has isometric tiled map like this.

<img src="isometric-tiled-map.png" width="240px">
<img src="isometric-tiled-map2.jpg" width="240px">


A player can move, shot, and killed by hitting the shot.
The world contains players, stage obstacles and power up items.

Control scheme is simple, swiping to move and tap to shot.
If you swipe left, then character moves left. We can move any directions including diagonal direction.

The angle of the gun follows the characters direction. If we move character to left, the gun turns left.

Each players can view the whole stage map though, they cannot check where objects(enemy, items, and so on) are.
they can only check it near the player.

A player choose the character before playing.
Each characters have difference in moving speed, kind of shot, visibility which means how long they can view objects, and so on.

After the game play, player rate(rank) are calculated. 
It can be the guide that to judge how strong the player is.

we get virtual money following game playing.
Money is used to update or add character, skill, and so on.

### Level Design
No level in the game. But we can build characters up.

## Technical
### Scenes
* Title
* Settings (it is possible to merged into title scene)
* Player Select
* Matching
* Stage Select (if it is random, stage select is not needed)
* Gameplay

### Controls/Input
* Swipe based controls
  * Swipe anywhere on the screen to move.
  * Tap to shot
  * Tap a button on the game to use characters skill (this is not important feature)
  * Double finger swipe to zoom the map
* Options
  * Gravity sensor to adjust direction of the player (feel that it is complex for users. want to find a alternative way)

### Classes/CCBs
* Scenes
  * Title
  * Settings
  * Player/Stage Select
  * Gameplay
* Nodes/Sprites
  * Entity (abstract superclass)
    * Player
  * WorldObject (abstract superclass)
    * Stage
    * Item
    * Bullet
* NetworkUtils
  * NetworkManager
  * JSONPacker

## MVP Milestones
### Week 1 (7/13 - 7/17/2015)
* Implement title scene without arts.
* Build simple rectangle stage
  * Wall collision check
* A player can move around the stage
* Control scheme for player

### Week 2 (7/20 - 7/24/2015) - _finishing a playable build_
* Prepare the lobby to matching
* Sync 2 players moving
* Implement simple shot and collision detection

### Week 3 (7/27 - 7/31/2015)
* Add kind of shots (shots can be non-moving object like a trap bomb if network delay is terrible to judge the hit detection)
* Put some items on the stage

### Week 4 (8/3 - 8/7/2015) - _finishing core gameplay_
* Refine images and animations
* Refine control scheme
* Improve network issues

### Week 5 (8/10 - 8/14/2015)
* Add characters
* Adjust the game balance
* Determine what other polish is needed

### Week 6 (8/11 - 8/15/2014) - _finishing the polish_
* Continue to refine animations, assets, and game balance
* Integrate analytics
* Screenshots
* Write game description for App store