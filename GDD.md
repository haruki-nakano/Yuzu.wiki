## Game Design
### Objective
Defeat other player on the stage.  

### Gameplay Mechanics
The game is 1on1 multi-play battle game. A player can move, shot, and killed by hitting the shot some times.
The world contains players, stage obstacles and power up items.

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
  * Swipe anywhere on the screen to move
  * Tap to shot
  * Tap a button on the game to use characters skill (this is not important feature)
  * Double finger swipe to zoom the map
* Options
  * Gravity sensor to adjust direction of the player (feel that it is complex for users. want to find a alternative way)

### Classes/CCBs
* Scenes
  * Main Menu
  * Stage Select
  * Gameplay
* Nodes/Sprites
  * Entity (abstract superclass)
    * Player
    * Shot
  * WorldObject (abstract superclass)
    * Stage


## MVP Milestones
### Week 1 (7/7 - 7/11/2014)
* Implement title scene logic
* Build simple rectangle stage
  * Collision check
* A player can move around the stage
* Control scheme for player

### Week 2 (7/14 - 7/18/2014) - _finishing a playable build_
* Implement keys and gates
* Rewind implementation -- get started on this ASAP!!
  * Start implementing objects immune to rewind

### Week 3 (7/21 - 7/25/2014)
* Finish and polish rewind implementation
* Level design -- playtest often!!
* Save user data -- how many bacon collected in each level

### Week 4 (7/28 - 8/1/2014) - _finishing core gameplay_
* Refine levels -- playtest even more often!!
* Refine control scheme

### Week 5 (8/4 - 8/8/2014)
* Level select scene
* Determine what other polish is needed

### Week 6 (8/11 - 8/15/2014) - _finishing the polish_
* Work on rewinding particle effects
* Integrate analytics
* Screenshots
* Write game description for App store
* Play around with Apportable to see if Android release is feasible
