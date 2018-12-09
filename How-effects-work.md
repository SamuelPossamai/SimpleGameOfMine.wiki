&nbsp;All effects inherits from _UnitEffect_ in "include/engine/uniteffect.h", and should reimplement
one or more methods, depending on what the effect does.

&nbsp;There is a limited number of things that effects can currently do, but they can be useful if
you want to create some special feature for some unit or skill. 

&nbsp;Effects can do something every time a _game step_ advance, to do so _doTurnEffect_ method should 
be reimplemented, by default it does nothing. It receives as parameters the unit and the duration left
before the effect wears off.

&nbsp;Effects can do something every time the unit wearing it attacks, to do so _doAttackEffect_
method should be reimplemented, by default it does nothing. It receives as parameters the unit attaking,
the one that is being attacked and the damage amount and must return the damage.

&nbsp;Effects can do something every time the unit wearing it attacked, to do so _doDefenseEffect_
method should be reimplemented, by default it does nothing. It receives as parameters the unit being attacked, the one attacking and the damage amount and must return the damage.

&nbsp;If both the one attacking and the one being attacked have effects, the effects on the one atacking will be called first.

&nbsp;Effects can affect the effective speed of an unit, to do so _doSpeedEffect_ should be reimplemented, by default it does not affect the speed. It receives as parameters the unit and the base
speed and must return the effective speed of the unit.

&nbsp;The duration of an effect is not determined by the effect object, it is determined by the call of
_addEffect_ method on the unit, there is also an optional parameter to this method that indicates if the
effect will be renewed if it finishs.

&nbsp;There is one method to add an effect, an method to remove an effect and one method to return the
list of the effects currently being applied to the unit in _Unit_ class.

&nbsp;The method _effectiveSpeed_ of _Unit_ calls _doSpeedEffect_ of all effects, so it will determine
the current speed of the unit.
