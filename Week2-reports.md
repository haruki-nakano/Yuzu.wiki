## 1. This week's plan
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

## 2.  Daily Review
###  Mon

     Liked
     - Implement hit test. It became more playable.

     Learned
     - It's difficult to use physics engine.
       Today I faced the bug probably in the physics library and after all,
       I couldn't find why happen it.

     Longed for
     - I ordered some assets to my Japanese friends.
       I learned it's hard to tell other people what I really want
### Tue

     Liked
     - Finish to create playable version!

     Learned
     - Current game play sometime happens just tapping in each shot range. I have to change it by adding something

     Lacked
     - I needed strong stomach

     Longed for
     - water state. I want to add strategic something

###  Wed

     Liked
     - Water state works good.
       Add some option flags in Constant.h to switch the control way.
       It's useful to test what's the best scheme.

     Learned
     - "Support multi-tap" means that support not only two, but also 3-5 fingers.

     Lacked
     - How to decide a winner. Although current battle rule looks good,
       but in that mode, just fighting tapping skill, no strategy.

     Longed for
     - I'll change the game rule, e.g. CTF(capture the flag)

### Thu
     Learned
     - I got used to use cocos physics engine.

     Lacked
     - I felt todays guest speakers English is easier to understand than before.
       But I still had hard time.

     Longed for
     - I thought it's time to refactoring
### Fri
     Lacked
     - items synchronization.
       When both of players got same item at same time, what should be happen?
       In each players view,
       it probably looks that opponent got item after them due to the delay. 

     Longed for
     - A wall on the stage to run away or hide
## 3. Week Review

### Accomplished
* Keep going to build simple stage
  * Wall collision check
* Implement simple shot and collision detection
  * Decide how to focus to the opponent
* Add hit points
* Support diagonal moving
* Add the state in the water
  * A duck in the water is never found from a duck on the grass