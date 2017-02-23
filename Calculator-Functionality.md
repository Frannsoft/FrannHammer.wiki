### NOTE: As of 0.5.0 (now live) Calculator functionality has been made obsolete.  This functionality has been covered by other devs in a much more robust manner.  See: http://rubendal.github.io/Sm4sh-Calculator/ (which consumes portions of this api)

### NOTE: As of 0.2.0 (now live) Calculator functionality is offline while it is being worked on.
(Below is documented for historical purposes).

Credit for all formulas goes to KuroganeHammer, SpaceJam and whoever else was involved in their discovery.

[FrannHammer.Core](https://github.com/Frannsoft/FrannHammer/wiki/Core-API-Documentation#calculator) contains the code documentation of the Calculator types and abilities.

What has been exposed to the Web Api so far is the ability to calculate the following:

- [Rage](http://api.kuroganehammer.com/swagger/ui/index#!/Calculator/Calculator_PostRage)
- [Vs Mode Knockback](http://api.kuroganehammer.com/swagger/ui/index#!/Calculator/Calculator_PostMoveVsKnockback)
- [Shield Stun - Normal](http://api.kuroganehammer.com/swagger/ui/index#!/Calculator/Calculator_PostMoveShieldStunNormal)

##### Rage

Let's start with Rage as it is the most straightforward.  Rage requires an attacker percent in the request.

/api/calculator/rage // - e.g., attacker's percent is at 100
body:{"attackerPercent": 100}

The response should be 1.0847826086956522.  NOTE: Swagger can populate the body based on the specified model and default data for you if you click inside the Model box on the right of the request.  It says "Click to set as parameter value" underneath.

While this amount of decimal places may be extreme, we want to be PRECISE.

(WIP)