# TDD
## Character Skills
**1. Fang - Dash**  
A stretch trail effect must be added following Fang's movement when using the Dash.  
Fang must be invulnerable when dashing. Deactivate collisions when in dash state. Might be achieved with an if_statement inside OnCollision.  
Ensure that no damage is recieved while dashing, and can dash through lasers.  
The player can only be able to dash inside the nav mesh. Any obstacles shortens the dash, and cannot jump over non-navmesh space.  
Cooldown: 2 seconds _(needs testing)_  
_(Design Team is considering adding a dash animation pose.)_  

**2. Fang - EMP Field**  
The field is represented using particles: A hemispherical electic field that grows from Fang to a certain radius. 
Similar particle effect as switch. _(Ideally, sphere mesh as a particle)._
The interaction is performed using a Kinematic Sphere Collider, part of the Player (or Fang) GameObject.  
This collider is created with radius 0. On activating the ability, it expands the collider radius, so it grows to the max range, and returns to 0 when the skill finishes.  


***
Instant, delay?

The particles effect and the collider radius must grow at the same speed. _(Only if the particles effect is not instantaneous, Design Team is considering this.)_  

***

The collider must interact with enemies and enemy bullets, so a new Collision Layer might be necessary.  
Enemies will need a new state: **Stunned**. In this state, they become static for some seconds. More details on this in next chapter.  
Cooldown: 7 seconds _(needs testing)_  
Full body animation.  

**3. Fang - Ultimate**  
**RESET** AoE

Bullets are spawned from the Player in a 360º AoE, hitting all enemies in the area.  
When using this skill, Fang becomes stationary until it ends (no movement, rotation or any other skill including Switch and shooting). This might be achieved cancelling the input that the scripts receive.  
The bullets do not appear at the same time:  
* 2 Burst of bullets are generated.  
* Each new bullet of the burst is generated with a small delay in time.  
* Each burst starts in the Front direction of the player.  
* One of the bursts rotates clockwise (adding a positive angle to the next bullet), and the other counter-clockwise (a negative angle).
* The total rotation for each burst is 540º (360+180).
* A new bullet will appear every 5 degrees of rotation. _(needs testing to define the appropiate angle)_

The duration of the animation and the bullet generation time must match.  
It is not necessary that the bullet generation matches the animation at every frame.  
The bullets (and their trails) should not be generated at the center position of Fang's GameObject, but at a certain radius of it, more or less matching the radius of Fang's arms during the animation ("average" radius of the arms on the animation).  
Cooldown: 15 seconds _(needs testing)_  
Full body animation.  

**4. Onimaru - Shield**  
An enery shield apears in front of Onimaru.  
A GameObject child of Onimaru that contains a mesh, collider, and particle effects.  
The default state of the Shield GameObject is "deactivated", and scaled to 0.  
On skill activation, the Shield object is activated and grows to proper size.  
_TO DEFINE: Shield mesh shape_  
_TO DEFINE: Collider shape_  
_TO DEFINE: Particle Effects_  
Cooldown: 7 seconds _(needs testing)_  
Secondary animations: Shield, Shield+Shoot.  

**5. Onimaru - Energy Blast**  
A 30º cone AoE originating at Onimaru's left arm that pushes back enemies. _(Angle and height of the cone needs balancing.)_  
Any enemy caught in the cone is pushed back. Direction = (enemyOrigin - coneOrigin). Distance = constant _(needs balancing)_.  
Does a bit of damage (30-50% of shot damage). _(Design Team is considering including this or not)._  
_TO DEFINE: Particle Effects_  
Cooldown: 7 seconds _(needs testing)_  
Secondary animations: Energy blast, Energy Blast+Shoot.  


> 5. **Ultimate**: Machinegun Overcharge. Oni becomes stationary (slower rotation), shoots an increased amount of bullets that are faster and deal


***

New enemy state: Stunned: Cannot move/attack. Electical particles around its body¿?¿?¿ Another color texture like hurt.