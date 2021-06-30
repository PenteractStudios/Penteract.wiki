# CORE GAME PILLARS
- Character switching
- Enemy hordes
- Improve skills

***

# PROGRESSION & CHALLENGE

## GAMEPLAY FLOW
[Editable chart](https://drive.google.com/file/d/1gsWabxn1_4NsEEiSOk9IOjlDvGd0kneV/view?usp=sharing)
### Level 1
![Game Flow Chart 1](https://cdn.discordapp.com/attachments/834110438043418674/855407108874567680/Captura.PNG)
### Level 2
![Game Flow Chart 2](https://cdn.discordapp.com/attachments/834110438043418674/855407288650170388/Captura.PNG)
### Boss Level
![Game Flow Chart Boss](https://cdn.discordapp.com/attachments/834110438043418674/855407472666476624/Captura.PNG)

***

# GAME MECHANICS
## PLAYER CHARACTER SKILLS
See [TDD](https://github.com/PenteractStudios/Penteract/wiki/6-Technical-Design-Document) for specific details on implementation.
1. **Character Switch**: Change from Fang to Onimaru and viceversa.

### Fang 
1. **Movement**: Fast speed.
2. **Shoot**
3. **Dash**
4. **EMP Field**
5. **Ultimate**

### 0-Nimaru
1. **Movement**: Slow speed.
2. **Shoot**  
![Onimaru Shoot](https://cdn.discordapp.com/attachments/834110438043418674/858045699904241684/Shooting.gif)
3. **Shield**  
![Onimaru Shield](https://cdn.discordapp.com/attachments/834110438043418674/858045711723266058/Shield.gif)
4. **Energy Blast**  
![Onimaru Blast](https://cdn.discordapp.com/attachments/834110438043418674/858045708039618560/Blast.gif)
5. **Ultimate**  
![Onimaru Ultimate](https://cdn.discordapp.com/attachments/834110438043418674/858045706388111410/Special.gif)

### Player Controls
| Skill | KeyBoard | PS Controller | XBox Controller |
| :---: | :---: | :---: | :---: |
| SWAP CHARACTERS | Spacebar | Triangle | Y |
| MOVEMENT | WASD | Left Joystick | Left Joystick |
| AIM | Mouse | Right Joystick | Right Joystick |
| SHOOT | LMB | R2 | RT |
| DASH/SHIELD | RMB | L2 | LT |
| EMP/BLAST | Q | L1 | LB |
| ULTIMATE | E | R1 | RB |
| SKIP DIALOGUES | F | X | X |

## ENEMY SKILLS

### Grunt
1. **Movement**: Slightly slower than Fang.  
2.1. **Melee Attack**: 10% health damage (Only melee Grunts).  
2.2. **Ranged Attack**: (Only ranged Grunts).  

### Special
1. **Movement**: Same as onimaru.
2. **Ranged Attack**: Beam of energy (like lasers).
3. **Melee Attack**: A strong dashing melee attack. Dash+sword.
AI: The Special will shoot while he is at distance form the player. Between each shot, he will move closer to the player and shoot again. If he gets close enough to the player, or the player approaches him, he will start spamming the melee attack. The distance to switch to this behavior is the distance that he can move with the dashing part of the attack. If the player manages to move away from it, it will start shooting again.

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

## ENVIRONMENTAL TRAPS
### Lasers
### Fire Floor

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

***

# LOSING
The loose condition in the game is to get both Characters killed.
When one of the characters is killed, it will be automatically switched for the other one.
The dead character will start recovering HP as usual, but will not be available until it has recovered full life.
If by that time the second character is also killed, the player will not have more available characters and it will be GAME OVER.