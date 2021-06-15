# TDD
## Character Skills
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