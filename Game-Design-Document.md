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

A duck moves vertical and horizontal direction by swipe. While you keep touching screen, it keeps moving to swipe direction.

The world contains ducks, stage obstacles and power up(or down) items.
Stage tiles affect the playing, e.g. if the duck is in the water tile, then other duck on the grass tile cannot check where it is.

The angle of the water gun follows duck's direction. If they move to left, the gun turns left.

Each players can only check a part of the stage since duck's eyesight is not good.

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
* Stage Select (if it is random, stage select is not needed)
* Gameplay

### Controls/Input
* Swipe based controls
  * Swipe anywhere on the screen to move.
  * Tap to shot
* Advanced features(Not included in core game play)
  * Tap a button on the game to use characters skill 
  * Double finger swipe to zoom the map

### Classes/CCBs
* Scenes
  * Title
  * Settings
  * Player/Stage Select
  * Gameplay
* Nodes/Sprites
  * Entity 
    * Player
    * Bullet
  * WorldObject 
    * Stage
    * Item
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
* Prepare the lobby to matching

### Week 2 (7/20 - 7/24/2015) - _finishing a playable build_
* Keep going to build simple stage
  * Wall collision check
* Implement simple shot and collision detection
  * Decide how to focus to the opponent
* Add hit points and time limit view on the screen
* Add Scanner
* Support diagonal moving
* Add the state in the water
  * A duck in the water never see from the grass and speed up
  * In water state, it cannot shot any bullets

### Week 3 (7/27 - 7/31/2015)
* Add wall on the stage
* Put some items on the stage
  1. A egg appears in random interval
  2. A egg has life points. If egg is broken, a item show up
  3. If a player touches the item, some effects happen
    * Heal
    * Invincible
    * Super shot
    * Move fast
    * Auto focus
* Prepare assets and add animations
  * Show up messages like "ready go" and "game set" on game start/end
  * Fade in/out between title and game play
  * A duck blanks if a bullet hits
  * Replace shot image

### Week 4 (8/3 - 8/7/2015) - _finishing core gameplay_
* Support multi resolutions problem
* Refine images and animations
* Refine the stage
* Improve network issues

### Week 5 (8/10 - 8/14/2015) - _finishing the polish_
* Add characters and shots
* Adjust the game balance
* Determine what other polish is needed
* Continue to refine animations, assets, and game balance
* Screenshots
* Write game description for App store
