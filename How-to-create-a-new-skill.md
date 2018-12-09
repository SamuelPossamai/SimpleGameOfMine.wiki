
&nbsp;To create a new skill, you need to create two files, one for the header, name it with your
skill name and append _.h_ to it and place it in "include/engine/skills", the other one will be 
the source, instead of appending _.h_, use _.cpp_ and place it in "src/engine/skills".

&nbsp;In the header file, include "unitskill.h" file and create a class for your skill that inherits
from _UnitSkill_. Now you will need to implement a virtual method from the base class the prototype
of the method is as follows:

	virtual UIntegerType action(Unit*, EngineMap*, ProjectileCreationInterface&, const Info&) override

&nbsp;Now you need to implement this method, to do so, see the related pages, after that you will be able
to use the skill for your unit.

### Related pages

* [How skills work](https://github.com/SamuelPossamai/SimpleGameOfMine/wiki/How-skills-work)
