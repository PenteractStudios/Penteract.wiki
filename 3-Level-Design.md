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

# LEVEL 1 BLOCKOUT
<img src="https://cdn.discordapp.com/attachments/834110438043418674/834175835446837279/unknown.png" alt="Level 1 Blockout 1" width="40%"/>
<img src="https://cdn.discordapp.com/attachments/834110438043418674/834176608532561940/unknown.png" alt="Level 1 Blockout 2" width="24%"/>
<img src="https://cdn.discordapp.com/attachments/834110438043418674/834177002587029535/unknown.png" alt="Level 1 Blockout 3" width="34%"/>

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



#### 1.1.2 - FIRST ENCOUTER - Plaza
![](https://media.discordapp.net/attachments/801170570255007785/834575974766608394/unknown.png?width=995&height=677)

#### 1.1.3 - SECOND ENCOUTER - Shopping area
![](https://cdn.discordapp.com/attachments/801170570255007785/836922651914141746/2ndEncounter.JPG)

INTERACTION:
* The door that hides the secret can be destroyed shooting at it.

### 1.2 - Transport Area
 
the platforms draw inwards, closing the exits of the area and forcing the player to undertake the encounter.<br/>

### 1.3 - Security Area


#### 1.3.1 -FOURTH ENCOUTER - Checkpoint bridge
![](https://media.discordapp.net/attachments/834110438043418674/841751195890221086/Sin_titulo.png?width=608&height=676)

#### 1.3.2 - FIFTH ENCOUTER - Factory Door
**CUTSCENE - Boss Fleeing**  
Camera interaction, pans to the Boss. Duke grumbles about the pesky litter chasing after him and calls the guards. -> See Boss going into Factory  
Lasers activate and enemies appear - starts the fifth encounter.

![](https://cdn.discordapp.com/attachments/801170570255007785/839181056934543370/security.PNG)

After defeating all the enemies, the factory door will open and a cutscene will trigger.

### 1.4 - CUTSCENE - Opening the factory
Once the encounter is finished and Fang/0-NMR approaches the factory door, cutscene is triggered.
 
## Level 2: Factory

![](https://cdn.discordapp.com/attachments/834110438043418674/849687903235473478/Lvl2Mockupwl.png)

### 1. Elevator

### 2. Catwalks

### 3. Fabrication

## Final Boss
--
