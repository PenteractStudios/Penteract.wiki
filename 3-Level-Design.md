### Chart Legend
[Chart - Google Drive Link](https://docs.google.com/presentation/d/1MEmgJrXYazNmTEdSZZaPIdhTU02CA7NnWhUUy71W7Yg/edit?usp=sharing)

![Chart legend](https://cdn.discordapp.com/attachments/834110438043418674/854777467537588264/Captura.PNG)

# DIALOGUES, CUTSCENES and TUTORIALS
![Dialogues Graph](https://cdn.discordapp.com/attachments/834110438043418674/854780322805841950/Captura.PNG)  
Find the dialogues text and explanations here: [World Bible Page](https://github.com/PenteractStudios/Penteract/wiki/1-World-Bible)
***

# ENCOUNTERS
## Level 1 - PLAZA
![Plaza Encounter](https://cdn.discordapp.com/attachments/834110438043418674/854778145235927060/Captura.PNG)

**Waves:**
* Wave 1 starts on trigger condition: Triggers after the initial cutscene is finished, when the player closes the Controls Tutorial.
* Wave 2 starts when all enemies of wave 1 are killed
* Wave 3 starts when all enemies of wave 2 are killed

## Level 1 - CAFETERIA
![Cafeteria Encounter](https://cdn.discordapp.com/attachments/834110438043418674/854780819745931272/Captura.PNG)

**Waves:**
* Wave 1 starts on Trigger Collision
* Wave 2 starts when all enemies of wave 1 are killed

## Level 1 - TRANSPORT
![Transport Encounter](https://cdn.discordapp.com/attachments/834110438043418674/854785472303333426/Captura.PNG)

**Waves:**
* Wave 1 starts on Trigger Collision
* Wave 2 starts when all enemies of wave 1 are killed

**Wave 2 as "Constant Wave":**
* 4 Grunts spawns every 10 seconds (max 28) _(time needs balancing)_
* 2 Ranged spawns every 10 seconds (max 14) _(time needs balancing)_
* Each enemy spawns at a random location inside the combat area

## Level 1 - SECURITY BRIDGE
![Security Bridge Encounter](https://cdn.discordapp.com/attachments/834110438043418674/854789260980256808/Captura.PNG)

**Waves:**
* Wave 1 starts on Trigger Collision
* Wave 2 starts when 2 enemies are left from wave 1
* Wave 3 starts when 4 enemies OR 2 ranged enemies are left from wave 2

**Lasers:**
* Lasers activate on Trigger Collision, and shoot a laser beam on animation finished.
* Laser beam duration is 3 seconds, and pauses for 2 seconds, then shoots again. _(needs balancing)_
* Lasers are activated in this order D->C->B->A, with a 0.5 seconds offset between each. _(time needs balancing)_
* Beams and pauses have the same time offset, making the lasers act like a wave, kind of pulling the player backwards.


## Level 1 - SECURITY
<img src="https://cdn.discordapp.com/attachments/834110438043418674/854812346010828800/Captura.PNG" alt="Security Encounter 1" width="30%"/>
<img src="https://cdn.discordapp.com/attachments/834110438043418674/854812517871779920/Captura.PNG" alt="Security Encounter 2" width="30%"/>
<img src="https://cdn.discordapp.com/attachments/834110438043418674/854812680072986624/Captura.PNG" alt="Security Encounter 3" width="30%"/>

**Waves:**
* Wave 1 starts on Trigger Collision
* Wave 2 starts when 2 enemies are left from wave 1
* Wave 3 starts when 4 enemies OR 2 ranged enemies are left from wave 2

**Lasers:**
* Lasers activate on Trigger Collision, and enter Phase 1
* Laser beam duration is 3 seconds, and pauses for 2 seconds, then shoots again. _(needs balancing)_
* Phase 2 starts at the same time as Wave 2, same for Phase 3 with Wave 3.

**Laser Phases:**
* Phase 1: A random permutation of ABCD is computed and then they are activated in that order, one at a time every 4s. Once the cycle is completed, a new permutation is computed and performed, and so on.
* Phase 2: Same as before, each laser lasting 4s, but one laser activation every 2 seconds. That way from the second activation onwards, there's always 2 lasers activated.
* Phase 3: Five pairs - AB, AC, CD, BD, BC. One random pair is activated during 2 seconds, then 1 second pause, and then another random pair is activated for 2 seconds. The same pair can be repeated consecutively.


***

***

***

***

***

***

***

***

***

***





### 1.1 - Leisure Area

![](https://cdn.discordapp.com/attachments/834110438043418674/834175835446837279/unknown.png)

#### 1.1.1 - Introduction cutscene
Fang jumps up to the balcony and takes cover against a wall. The camera pans to Duke, who is walking out of the Milibot Offices. During this animation, Rosamonde will explain your contract and your objective: kill Duke.

The camera returns to Fang and the player gains control of the character.

#### 1.1.2 - FIRST ENCOUTER - Plaza
![](https://media.discordapp.net/attachments/801170570255007785/834575974766608394/unknown.png?width=995&height=677)

TUTORIAL:
* Dash Button
* CC Button
* Shoot Button
  * If the player shoots Duke: He will get hurt and move backwards, a barrier will turn on between him and Fang.
  * If the player moves too close to Duke: He will turn around and step behind the barrier that turns on inmediately.

COMBAT:
* 1st Wave: 4 melee grunts appear in the area.
* 2nd Wave: When there is only one enemy left 5 more enemies appear.
* 3rd Wave: When there's only one enemy left, 6 enemies appear

EXPLORATION:
* Find 1st Secret. _Part 1/4 for defensive power-up._

INTERACTION:
* The doors unlock automatically when combat ends.

#### 1.1.3 - SECOND ENCOUTER - Shopping area
![](https://cdn.discordapp.com/attachments/801170570255007785/836922651914141746/2ndEncounter.JPG)

TUTORIAL:
* Swap Character Button (can't move until you do it).

COMBAT:
* 1st Wave: When the player reaches the trigger three grunt enemies spawn falling over the three tables placed in the lower zone of the shopping area and smashing them, after that, they will start attacking the player.
With a delay of 3 seconds, three more grunts spawn on the right side of the shopping zone and behind them also spawn two ranged enemies that will aim to shoot the player as long as he can see them through the gameplay camera. If not, the enemies will aproach the player until they are inside the gameplay camera field of view. All of them will start attacking the player after finishing their spawn animation.
* 2nd Wave: After all the enemies of the first wave are dead, on the left side of the Shopping area, 5 grunts will spawn and behind them 3 more ranged enemies spawn too, all of them will start attacking the player after finishing their spawn animation.

EXPLORATION:
* Find 2nd Secret. _Part 2/4 for defensive power-up._

INTERACTION:
* The door that hides the secret can be destroyed shooting at it.
* The door at the end of the bridge unlocks automatically when the combat ends.

### 1.2 - Transport Area

![](https://cdn.discordapp.com/attachments/834110438043418674/834176608532561940/unknown.png)

#### 1.2.1 - THIRD ENCOUTER - Transport Area
> # TODO NIL
> The player can keep exploring peacefully on the outer part of the area. At the moment that he crosses to the central circular area, the platforms that connect it to the outer parts draw inwards, closing the exits of the area and forcing the player to undertake the encounter.<br/>
> _TO DEFINE:_<br/>
> _Does it need a cutscene/gameplay freeze/camera focus, to see the paths closing?_

> - Combat:
> _Design BIG encounter here. (Include explosive barrels and fire)_
> - Interaction:
> _TO DEFINE:_<br/>
> _Hack computers with Fang to reopen bridges vs Automatically reopen._
> - Exploration:
> Find 3rd Secret. _TODO: Define secret_

### 1.3 - Security Area

![](https://cdn.discordapp.com/attachments/834110438043418674/834177002587029535/unknown.png)

#### 1.3.1 -FOURTH ENCOUTER - Checkpoint bridge
![](https://media.discordapp.net/attachments/834110438043418674/841751195890221086/Sin_titulo.png?width=608&height=676)

EXPLORATION:  
* Find 4th Secret. _Part 4/4 for defensive power-up._ 

COMBAT:<br/>
The door to the next area is open by default. This combat can be skipped if the player goes directly to FIFTH ENCOUNTER instead of exploring.  
If the player has discovered the secret, the enemies had time to move and chase him, so when he goes back to the bridge, new enemies will be found there.

The encounter is triggered when the player is exiting the auxiliary rail bridge. The door out will close and the enemies will start to spawn now.

_Note that in this encounter the enemies will appear walking from outside the area, not spawned as usual (they can be spawned outside of the camera area)._
* 1st Wave: 5 Melee Grunts appear at each side of the area, surrounding the player.
* 2nd Wave: When 2 of these Grunts are left, 4 more Grunts escorting a Special enemy will come also from each side.
* 3rd Wave: This wave is trigged when a total of 4 enemies are left, or when both Special units are killed. 3 more Grunts from each side.
When the 3rd Wave is cleared, the door to the next area will open automatically.

* HEAT DISPENSERS: These environmental traps will emit particles of steam for 2 seconds, at intervals of 3 seconds. If the player or an enemy is in the area of the steam, they will get damaged every 0.5 seconds.

#### 1.3.2 - FIFTH ENCOUTER - Factory Door
**CUTSCENE - Boss Fleeing**  
Camera interaction, pans to the Boss. Duke grumbles about the pesky litter chasing after him and calls the guards. -> See Boss going into Factory  
Lasers activate and enemies appear - starts the fifth encounter.

![](https://cdn.discordapp.com/attachments/801170570255007785/839181056934543370/security.PNG)

COMBAT:  
* 1st Wave: Appears first gang of enemies and starts lasers phase 1.
* 2nd Wave: When only one is left, second gang appears. When there are only 5 enemies left, lasers enter phase 2.
* 3rd Wave: When there's only 2 enemies left, third gang appears. When there are 8 enemies left, lasers enter phase 3. When every enemy is defeated, the lasers stop.  
* LASER TURRETS: 4 turrets, protected by a force field, can activate 4 lasers between them, namely A B C and D. They have 3 behavior phases. 
    * Phase 1: A random permutation of ABCD is computed and then they are activated in that order, one at a time, every 4s. Once the cycle is completed, a new permutation is computed and performed, and so on.
    * Phase 2: Same as before, each laser lasting 4s, but one laser activation every 2 seconds. That way from the second activation onwards, there's always 2 lasers activated.
    * Phase 3: Five pairs - AB, AC, CD, BD, BC. One random pair is activated during 2 seconds, then 1 second pause, and then another random pair is activated for 2 seconds. The same pair can be repeated consecutively. Unlike previous phases these activations are done without previous hint.

After defeating all the enemies, the factory door will open and a cutscene will trigger.

FOR VS3: TOUCHING THE DOOR TRIGGERS WIN STATE

### 1.4 - CUTSCENE - Opening the factory
Once the encounter is finished and Fang/0-NMR approaches the factory door, cutscene is triggered. Rosamonde will explain that, connecting 0-NMR to the panel besides the door, Syntetika hackers can hack the door by restoring Fang's old register in Milibot database temporarily.
 
## Level 2: Factory

![](https://cdn.discordapp.com/attachments/834110438043418674/849687903235473478/Lvl2Mockupwl.png)

### 1. Elevator

### 2. Catwalks

### 3. Fabrication

## Final Boss
--
