# CORE GAME PILLARS
- Character switching
- Enemy hordes
- Improve skills

***

# GAME MECHANICS
## PLAYER CHARACTER SKILLS

> 1. **Character Switch**: Change from Fang to Onimaru and viceversa.

* **FANG** 
> 1. **Movement**: Fast speed.
> 2. **Shoot**: Dual handguns. High damage / Low Firerate / Click to fire.
> 3. **Dash**: Moves forward fast. Long Distance / Low Cooldown / Dashing through enemies damages them.
Trail, preguntar Nil.
Make invulnerability. control If dashing state for damage
Pose de Dash?
colisio lasers?
> 4. **EMP Field**: Electric explosion in an area. Stun / Long Cooldown.
Kinematic Sphere collider around Fang "bullet? or a new capa that destroys enemy bullets??". Inits at radius 0, expands while activated to a maximum and return to radius 0.
Need implementation of function to modify sphere collider radius.
Particulas esfera electirca que s'expandeix.
New enemy state: Stunned: Cannot move/attack. Electical particles around its body¿?¿?¿ Another color texture like hurt.
> 5. **Ultimate**: 360º shooting. Fang becomes stationary, does 2 twists and shoots in every direction.
Bullets appear begining at front vector of the player.
each 2-10º a new bullet appear with a time offset each time in both directions (positive and negative angles)
each burst is 360º
Disable any player movement or rotation.

* **0-NIMARU**
> 1. **Movement**: Slow speed.
> 2. **Shoot**: Machinegun. Low Damage / High Firerate / Hold to fire.
> 3. **Shield**: Semicircle shield (90º): Medium duration / Move slower / Return damage blocked in a cone (90º) / Medium cooldown.

> 4. **Energy Blast**: Forward energy blast that push enemies backwards. Cone / Long / Low damage / Long cooldown.
> 5. **Ultimate**: Machinegun Overcharge. Oni becomes stationary (slower rotation), shoots an increased amount of bullets that are faster and deal more damage.

* Controls
> **Movement**: WASD / Left Joystick  
> **Aim**: Mouse / Right Joystick  
> **Shoot**: LMB  
> **Dash/Shield**: RMB  
> **CC**: Q  
> **Special**: E  

## ENEMY SKILLS

* **GRUNT**
> 1. **Movement**: Slightly slower than Fang.  
> 2.1. **Melee Attack**: 10% health damage (Only melee Grunts).  
> 2.2. **Ranged Attack**: (Only ranged Grunts).  

* **SPECIAL**
> 1. **Movement**: Same as onimaru.
> 2. **Ranged Attack**: Beam of energy (like lasers).
> 3. **Melee Attack**: A strong dashing melee attack. Dash+sword.
> AI: The Special will shoot while he is at distance form the player. Between each shot, he will move closer to the player and shoot again. If he gets close enough to the player, or the player approaches him, he will start spamming the melee attack. The distance to switch to this behavior is the distance that he can move with the dashing part of the attack. If the player manages to move away from it, it will start shooting again.

## ITEMS & POWERUPS
Three collectibles can be found hidden throughout each Level. They are called "Upgrade Cells".
When finding all 3 Cells of one level, both Fang and Onimaru will recieve a permanent upgrade in one of their skills, that can be accumulated through the following stages of the game.
This upgrade is recieved at the moment the last Cell is found.

* Level 1 Upgrades
  * Fang: Dash - hurts enemies that it touches.
  * Onimaru: Shield - bounces bullets.

* Level 2 Upgrades
  * Fang: PEM Field - Damage increase to enemies affected
  * Onimaru: Energy Blast - Damage increase to enemies affected

***

# PROGRESSION & CHALLENGE

## GAMEPLAY FLOW
### Level 1

* [Editable chart](https://drive.google.com/file/d/1gsWabxn1_4NsEEiSOk9IOjlDvGd0kneV/view?usp=sharing)
* [Image](https://drive.google.com/file/d/1gsWabxn1_4NsEEiSOk9IOjlDvGd0kneV/view?usp=sharing)

***

# UI

## GAME MENUS

![](https://media.discordapp.net/attachments/834110438043418674/849442634846175243/Game_screens_diagram.png?width=1046&height=677)

## HUD

### General View
![](https://media.discordapp.net/attachments/834110438043418674/849284142566604840/Mockup.png?width=1203&height=677)
![](https://media.discordapp.net/attachments/834110438043418674/849284569718325308/Layout_Skills_panel.png)


### Character Switch

![](https://media.discordapp.net/attachments/834110438043418674/849282995970244678/gifswitch.gif)

### Life + Cooldowns
* Loosing life + Hurt overlay
* Recovering Life
* Skill Cooldown
* Skill Duration  

![](https://cdn.discordapp.com/attachments/834110438043418674/849288669171810375/lifecooldowns.gif)

### Dialogues + Tutorials
![](https://cdn.discordapp.com/attachments/834110438043418674/849290483326648380/dialoguetutorial.gif)

### 9. Tutorials and Powerups
![](https://media.discordapp.net/attachments/772174897362894889/849530880166723614/Layout_text_Tuto__Powerup.png?width=1218&height=676)

## DIALOGUES
_(Find the dialogues text in "World Bible" page)_  
Each dialogue popup is represented by the name and portrait of the talking character and its lines inside a textbox.  
If the same character says multiple lines, these might be divided in separated textboxes.  
The following example would be printed in 2 textboxes, one after the other, in the same dialogue popup.

**Fang**:  
> Hello!

**Fang**:  
> How are you?


### 1. Intro Cutscene
The intro cutscene will be played from a video stream, so the dialogues here will not have to be scipted in the engine.  
This video will be generated using Maya rendering.  
During the cutscene, there must appear an in-game SKIP button, that leads to the moment indicated in "World Bible" page.  
At this moment the game starts and the 1st tutorial (Fang Skillset) appears.  

### 2. Tutorials
The tutorials appear at the upper center of the screen.  
After a tutorial appears in the screen, the game time should be stopped, so the player or enemies cannot move or shoot, and the animations are paused, etc. (The time stops after the sliding animation of the tutorial window.)  
The game time reactivates at the moment the player inputs the key to close the tutorial (spacebar). (The time reactivates before closing the window, to be able to perform the close button and sliding animations.)  

### 3. Dialogues
The dialogue windows will mostly appear during cutscenes.  
Even so, some short dialogues will appear during some parts of the game (when finding an Upgrade or after some combats).  
These dialogue windows will not block the game time, as they appear in "resting phases" of the gameplay.  
The player should be able to advance though them and close them using the spacebar, while playing normally.

### 4. Upgrades
The Upgrades windows appear in the same place as the Tutorials, but behave like Dialogues (they do not stop time).

***

# LOSING
QUan et maten un personatge, no pots tornar a ell fins que s'hagi curat del tot. SI el 2n personatge també mor, lose.