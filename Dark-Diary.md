Game Design Document
## Table of Contents
  * [Game Design](#game-design)
    * [Objective](#objective)
    * [Gameplay Mechanics](#gameplay-mechanics)
    * [Level Design](#level-design)
  * [Technical](#technical)
    * [Scenes](#scenes)
    * [Controls/Input](#controlsinput)
    * [Classes](#classessks)
  * [MVP Milestones](#mvp-milestones)
    * [Week 1](#week-1)
    * [Week 2](#week-2)
    * [Week 3](#week-3)
    * [Week 4](#week-4)
    * [Week 5](#week-5)

---

![](https://scontent.xx.fbcdn.net/v/t34.0-12/13664673_1055419371211907_474762823_n.jpg?oh=35b47ce107331d27652fcbf2155dc86b&oe=578A3D7C)
![](https://scontent.xx.fbcdn.net/v/t34.0-12/13643998_1055419434545234_1530059757_n.jpg?oh=be9126cf8ed940f759987e849f61c16b&oe=578A2C1D)
![](https://scontent.xx.fbcdn.net/v/t34.0-12/13644335_1055419447878566_886543746_n.jpg?oh=cc3daef81f444afd9d8fd98332c496c7&oe=578A984C)
![](https://scontent.xx.fbcdn.net/v/t34.0-12/13664617_1055419474545230_1030735588_n.jpg?oh=8075a23efc553666caae314c56eda014&oe=578AAB58)
![](https://scontent.xx.fbcdn.net/v/t34.0-12/13644187_1055419507878560_1254203352_n.jpg?oh=bc7c2fe02bcfd218628450003c0ba046&oe=578A76D0)
![](https://scontent.xx.fbcdn.net/v/t34.0-12/13649434_1055419531211891_1664809302_n.jpg?oh=96cd8368ff8e0e4daae9a52177c14f68&oe=578AAE54)
![](https://scontent.xx.fbcdn.net/v/t34.0-12/13643975_1055419561211888_368687654_n.jpg?oh=9d8a34c1d2f50aaf88dd7d945016ac6b&oe=578AA1EA)
![](https://scontent.xx.fbcdn.net/v/t34.0-12/13664377_1055419657878545_522712556_n.jpg?oh=0b5f5abebb13b85bbecb44165a38a8cf&oe=578A9000)

### Game Design

#### Objective
The goal of this game is to collect all the journal pages. 

#### Gameplay Mechanics
Single player objective game where player have to find the specified amount of journal pages for each level before time runs out. Hold the light to the hidden page for few seconds to collect the pages.
#### Level Design
Currently there will be only one level.

Future levels:
* Obstacles
* Weather (fog, rain, etc)
* Dimmer light
* Time pass faster
* Pages more hidden
* Fake journal pages that make time pass faster

[Back to top ^](#)

---

### Technical

#### Scenes
* Game Scene
* Menu Scene
* Journal Scene

#### Controls/Input
Use touch to control an SKNode to illuminate nearby areas.
#### Classes/SKS
* Classes
  * MSButtonNode
  * GameScene
  * MenuScene
  * MSReferenceNode
  * MainMenu
  * Light
* SKS
  * Menu
  * MainScene
  * GameScene
  * Level1
  * Level2
  * Light
  * Page

[Back to top ^](#)

---

### MVP Milestones
[The overall milestones of first playable build, core gameplay, and polish are just suggestions, plan to finish earlier if possible. The last 20% of work tends to take about as much time as the first 80% so do not slack off on your milestones!]

#### Week 1
_planing your game_
* ~~Plan the GDD~~
* ~~Make basic game scene~~
* ~~Code the basic mechanics:~~
   * Move light iff light is being touched
   * Add pages at random position
   * Remove pages
* ~~Add buttons~~
* ~~Test for bugs/try to break the game~~
* ~~Debug~~
* ~~Add timer~~
* ~~Add menu page~~
* ~~Add game over and victory~~
* ~~Add pause~~

#### Week 2
_finishing a playable build_
* ~~Slow down camera and light speed~~
* ~~Add main menu effects~~
* Implement music control
* Implement different level(s)
* ~~Modify arts~~
* ~~Test for bugs/ break the game~~
* ~~Debug~~

#### Week 3
* Continue with implementing levels
* Polish the game
* Polish levels other than level 1/tutorial
* Add more artworks
* Add stories
* Implement music control
* Have self/others to test the game
* Debug

#### Week 4
* Add effects
* Add the journal scene and the pages and stories
* More testing
* Debug

#### Week 5
_submitting to the App Store_
* Final testing for bugs
* Debug

[Back to top ^](#)