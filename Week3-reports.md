## 1. This week's plan
* Add wall on the stage
* Put some items on the stage
  1. A egg appears in random interval
  2. A egg has life points. If egg is broken, a item show up from it
  3. If a player touches the item, some effects happen
    * Heal
    * Invincible
    * Super shot
    * Move fast
    * Auto focus
* Prepare assets and add animations
  * Show up messages like "ready go" and "game set" on game start/end
  * Fade in/out between title and game play
  * A duck blinks if a bullet hits
  * Replace shot image

## 2.  Daily Review
###  Mon

     Liked
     - Finished synchronizing item
       Probably fixed network issue

     Learned
     - I found that once a player approaches the other player,
       it often happen that they keep firing

     Longed for
     - Add a kind of firing

### Tue

     Liked
     - Added many guns for firing.
       Each gun looks weak/strong point for other guns.
       It makes the game interesting.

     Lacked
     - Some bugs are not fixed yet

     Longed for
     - Random item on the stage

###  Wed

     Liked
     - Added firing state. While a character keeps firing,
       it keeps character's head direction even if moving.

     Learned
     - How "const" works in C++
     - Casting

     Longed for
     - Someone feels moving speed on the grass is annoying
       because the speed in the water is fast
       and apparent difference between water and grass state is small.
       It's better to add some effects if a character moves in the water

### Thu

     Liked
     - Finally I succeed to fix the bug that a duck walks though the wall

     Lacked
     - Sometime egg disappear on multiplay.
       It's difficult to reproduce and figure out what's happened.

     Longed for
     - I'm waiting for some assets which ordered to my friends.
       It's hard to tell what I really want, even if talk with my native language.

### Fri

     Liked
     - In gameplay testing, some people looked excited my game.

     Learned
     - It depends on play style to understanding how to control a player.
       In gameplay testing,
       Someone who plays on iPad with standing was using only one finger
       because he had to hold iPad by the other hand.
     - For now, weapons are picked randomly.
       I found that some weapons combination makes the game prolong.

     Longed for
     - Add some feature to prevent the game prolong.

## 3. Week Review

### Accomplished
* Add the type of water gun
  * It makes the game interesting 
* Add wall on the stage
* Put some items on the stage
* Adjust the game balance
  * Network problem
  * hit detection
  * Do not allow firing in too small interval
* Prepare assets and add animations
  * duck images
  * Fade in/out between title and game play
  * A duck blinks if a bullet hits