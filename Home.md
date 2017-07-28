Welcome to the Bazooka-Bunny wiki!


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
    * [Week 6](#week-6)

---

### Game Design

#### Objective
[explain the goal of the game]
spend as much time as possible sliding over obstacles.

#### Gameplay Mechanics
[detail the game mechanics, do not include anything about theme/artwork]
a mirrored feature where there are enemies hidden in the water and only able to be seen as cast shadows

#### Level Design
[describe what a typical level or puzzle would look like]
One moves across the screen in a similar manner to jetpack joyride accept ones reflection can be seen in the bottom third of the screen. One must follow the path while at the same time paying attention the their reflection

[Back to top ^](#)

---

### Technical

#### Scenes
* [list the different scenes/screens used in the game]
	Scene One: scene one is an endlessly regenerated side scroller

#### Controls/Input
[describe the control scheme used in the game]
Single finger tap to jump on obstacles. Tap on main menu to start game. Tap on restart button to reload level.

#### Classes/SKS
* Classes
  * [list classes needed and some basic information about required implementation]
  * GamGameScene.swift - Core game loop and functionality
  * Hero.swift - Hero art and animation
  * Enemy.swift - Enemy/Obstacle art and animation
  * Level_1.swift - level 1 Art and Animation

* SKS
  * [list SKS files you will need to create]
  * MainMenu.sks
  * GameScene.sks
  * Hero.sks
  * Enemy.sks
  * Level_1.sks
  * NotYet.sks


[Back to top ^](#)

---

### MVP Milestones
[The overall milestones of first playable build, core gameplay, and polish are just suggestions, plan to finish earlier if possible. The last 20% of work tends to take about as much time as the first 80% so do not slack off on your milestones!]



#### Week 1
_planing your game_
_finishing a playable build_
* [goals for the week, should be planning game and finishing a playable game]

* Monday: prototyping
  * ~~Finish prototyping modulars core design templates for scene (4 hours)~~
  * ~~Get design feedback from Tassos and others (1 hour)~`
* Tuesday: Complete prototype with all necessary design for first level
  * ~~Make Prototypes for all generating platforms (platform)~~
  * ~~Make Prototypes for all generating platforms (enemies)~~
  * Make Prototypes for all generating platforms (coins)
  * ~~Develop plan for core game mechanic and how to create it by Thursday.~~
    * Core game reflection mechanic will be done through enum, and SKspritenodes, and 
  * ~~Decide which generating platform templates to use in x-code (1 hour)~~
    * ~~idealized first level created~~
    * ~~MVP will consist of only continuous unvaried platform without falling death mechanism.~~
  * ~~Adjust unit metrics to match super Mario run and jetpack joyride (1 hour)~~
    *
* Wednesday: programming level design
  * ~~Meet with Tasso’s to get input about programming level design and game mechanic (1 hour)~~
  * ~~Continue programming level design and game mechanic (4 hours)~~
    *~~Program Hero Mechanic (1 hour)~~
    *~~Program GameScene Mechanic (1 hour)~~
    *~~Program Program Enemy Mechanic (2 hours)~~ (decided not go do with enemy mechanic)
* Thursday: Programming Level Design
  * Programming level design and game mechanic (5 hours)
    *~~Program physics for nodes (1 hour)~~
    *Program Home screen (1 hour)
    *~~Program score counter ( 1 hour)~~
    *~~flexibility time (2 hours)~~
* Friday: Finish Programming Level Design
    *Finish programming level design (2hours)
    *~~flexibility time (3 hours)~~

#### Week 2
* [goals for the week, should be finishing all core gameplay]
* Monday: Refine Spritekit mirroring mechanic
  * ~~Finish Design Document~~
  * ~~Program Mirroring mechanic (5 hours)~~
* Tuesday: Refine final design
  * Program high score counter
  * ~~Pick font for final design~~ (Futura Condensed Medium) (30 minutes)
  * ~~Make restart text a child of the button (30 minutes)~~
  * Fix Jump Glitch (1 hours)
  * Improve Tactile Responsiveness (1 hour)
  * ~~Add Sound mechanic using AV Foundation(1 hour)~~
* Wednesday: Refine final design
  * Add panel for "high score and restart"after dying (3 hours)
  * Add main Menu for game (2 hours)
* Thursday: add artwork into final design
  * Add artwork to replace primitive sprites. (4 hours)
* Friday: User testing
  * ~~Figure out how to render game MVP on phone (2 hours)~~
  * Make list of questions for user testing session (1 hour)
  * User Testing: Get feedback on ways to improve MVP for Launch (2 hours)



#### Week 3
_starting the polish_
_submitting to the App Store_
* [goals for the week, should be  starting and finishing the polish -- demo day on Saturday!]

* [goals for the week]

* Monday:
  * Polish aesthetics of regular gameplay (2 hours)
  * Apply suggestions from last weeks user testing (1 hour)
  * Polish aesthetics for restart button and Main Menu (2 hours)

* Tuesday: Firebase - 
  ** Adding Firebase/facebook login
	*Setting up firebase account and installing pods (2 hours)
	*creating database for highscore and linking it to the app (2 hours)
	*linking game with facebook sdk and getting login working (1 hour)
	*getting facebook accounts/score to the firebase database via the game  (2 hours)
* Wednesday:
  * Persistent “saved” high score load to firebase (2 hours)
  * Display leaderboard with other friends high scores (2 hours)
  * Add analytics (1 hour)
* Thursday:
  * Meeting with tassos on how to submit on the app store (1 hour)
  * Polish ending to first level (4 hours)
* Friday:
  * Adding Firebase/facebook login
     *Setting up firebase account and installing pods (2 hours)
     *creating database for Highscore and linking it to the app (3 hours)


    #### Week 4 _submitting to the App Store_

* Monday:
  * Finalize with user testing and make sure all features are working as intended. (3 hours)
  * Make sure all credits are attributed in a credit scene. (2 hours)
* Tuesday:
  * Apple developer account and certificates are set up and ready for submission. (3 hours)
  * Create screenshots for all device sizes supported (2 hours)
* Wednesday:
  * Write out documentation for app store (2 hours)
  * Work out a presentable icon for the iOS desktop screen (3 hours)
* Thursday:
  * Work out information/payment for developer account ( 3 hours)
  * Flexibility time for delays (2 hours)
* Friday:
  * Flexibility time for delays (5 hours)

[Back to top ^](#)