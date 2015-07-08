## Game Design
### Objective
Collect all the bacon in each level. Levels should feature a single puzzle and focus on of reflex based challenges. This rule might be broken in early levels while the controls are being taught.

### Gameplay Mechanics
The game uses normal platformer physics. A player can move, jump and climb. Enemies are killed by jumping on top of them. The world contains the player, enemies, platforms, and objects (e.g. bacon, keys, gates).

The player can rewind time (all the way to the start of the level). In early levels rewind can be used to undo mistakes. In later levels the game will introduce objects that are do not rewind. An example of this would be a key at the bottom of a pit the player cannot jump out of. The play jumps down to retrieve the key and then rewinds time -- the key will come back to the top of the pit with the player. This will allow for more variation in level creation.

### Level Design
Levels should be focused around a single puzzle that either introduces a new mechanic, tests the players recall of an old mechanic, or combines mechanics to create a more challenging experience.

Since the controls rely on swipes and not a joystick like normal platformers, levels should be laid out horizontally. Levels should not force a player to backtrack. It is best to design levels so the player can flow through them without having to repeatedly stop.


## Technical
### Scenes
* Main Menu (needs continue button to avoid level select when possible)
* Level Select
* Gameplay

### Controls/Input
* Swipe based controls
  * Swipe left/right to move left/right
  * Swipe up to jump
  * Tap to cancel movement
  * When near ladder, swipe up/down to climb
  * Tap and hold to rewind time

### Classes/CCBs
* Scenes
  * Main Menu
  * Level Select
  * Gameplay
* Nodes/Sprites
  * Entity (abstract superclass)
    * Player
    * Enemy
  * WorldObject (abstract superclass)
    * Bacon
    * Keys
    * Gates


## MVP Milestones
### Week 1 (7/7 - 7/11/2014)
* Implement platformer physics
  * Add gravity to all entities/objects
  * Entity movement
    * Jump
    * Climbing
    * Resolve player/enemy death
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

