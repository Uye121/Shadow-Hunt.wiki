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
  * [Task To Do](#task-to-do)
  * [MVP Milestones](#mvp-milestones)
    * [Week 1](#week-1)
    * [Week 2](#week-2)
    * [Week 3](#week-3)
    * [Week 4](#week-4)
    * [Week 5](#week-5)

---

### Game Design

#### Objective
The goal of this game is to collect all the journal pages. 

#### Gameplay Mechanics
Single player objective game where player have to find the specified amount of journal pages for each level before time runs out. Hold the light to the hidden page for few seconds to collect the pages.
#### Level Design
Currently there will be only one level.

Future levels:
* ~~Obstacles~~
* Weather (fog, rain, etc)
* ~~Dimmer light~~
* ~~Time pass faster~~
* Pages more hidden
* Fake journal pages that make time pass faster
* ~~Add killer~~
* Add confusing elements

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

### Task To Do
* Considering removing the random boxes because players will either collect all of them or not collect at all
* Objectives other than running away from the killer and collecting pages
* Find exit or something similar
* More visually appealing
* Have bombs not spawn near the beginning scene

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
* ~~Implement music control~~
* ~~Implement different level(s)~~
* ~~Modify arts~~
* ~~Test for bugs/ break the game~~
* ~~Debug~~

#### Week 3
* ~~Continue with implementing levels~~
* ~~Polish the game~~
* ~~Polish levels other than level 1/tutorial~~
* ~~Add more artworks~~
* ~~Implement music control~~
* ~~Have self/others to test the game~~
* ~~Debug~~

#### Week 4
* ~~Add effects~~
* ~~Add the journal scene and the pages and stories~~
* ~~More testing~~
* ~~Debug~~

#### Week 5
_submitting to the App Store_
* ~~Final testing for bugs~~
* ~~Debug~~

[Back to top ^](#)