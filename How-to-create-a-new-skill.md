
# How skills work

&nbsp;All skills in the game inherits from _UnitSkill_ class in "include/engine/unitskill.h".
It's an abstract class with a virtual pure method named _action_, this method must be implemented
and it will determine what the skill does.

&nbsp;The action method receive four parameters and returns an integer. The four parameters are the unit that is performing the skill, the map of the engine where the unit is(it contains information about other
units in the game, so if you need to do anything to other units, like attacking, you will need to use this), the projectile creation interface(it's used to create projectiles), and a _UnitSkill::Info_ variable. The last one contains some information about the _angle_ and _step_ of the skill, I will explain about these two later.

&nbsp;The _action_ method will be called several times during the performance of a skill, but it may
do different things based on the current _step_ of the skill, this information represents how many
_game steps_ have passed since the unit started performing the skill. The return of the method is
related to this, the value returned represents after how many _game steps_ the _action_ will be
called again.

&nbsp;_UnitSkill_ class may receive an argument in the constructor, it is meant to inform if the skill
needs an angle to performed or not(if true it needs), if no parameter is passed it will need an angle.
If it does not need an angle it will not ask the controller of the unit to choose an angle.

&nbsp;To finish the skill, _action_ must return zero, if it never returns zero, the skill will not 
finish and the unit will perform it without being able to stop.
