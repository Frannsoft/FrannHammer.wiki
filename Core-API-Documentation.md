# KuroganeHammer.Data.Core

This is used internally by the Web Api, but can be consumed normally.  Contains all of the Core model classes for scraping the existing KH site as well as all calculator logic (mimicking the existing calculator app).

NOTE: Does not have the actual site-scraping logic.  That can be found in the .WebScraper project in this repo.

## Calculator

Handles all calculations dealing with actionable move data.

### GrabDuration(data)

Returns the calculated grab duration frames.

| Name | Description |
| ---- | ----------- |
| data | *KuroganeHammer.Data.Core.Calculations.GrabDurationProblemData*<br> |

#### Returns



### Hitlag(data)

Returns the calculated Hitlag.

| Name | Description |
| ---- | ----------- |
| data | *KuroganeHammer.Data.Core.Calculations.HitlagProblemData*<br> |

#### Returns



### Hitstun(knockbackGrowth)

Returns the calculated Hitstun.

| Name | Description |
| ---- | ----------- |
| knockbackGrowth | *System.Double*<br> |

#### Returns



### LedgeIntangibility(data)

Returns the calculated LedgeIntangibility.

| Name | Description |
| ---- | ----------- |
| data | *KuroganeHammer.Data.Core.Calculations.LedgeIntangiblityProblemData*<br> |

#### Returns



### PikminGrabDuration(data)

Returns the calculated Pikmin grab durations frames.

| Name | Description |
| ---- | ----------- |
| data | *KuroganeHammer.Data.Core.Calculations.PikminGrabDurationProblemData*<br> |

#### Returns



### Rage(data)

Returns the calculated rage.

| Name | Description |
| ---- | ----------- |
| data | *KuroganeHammer.Data.Core.Calculations.RageProblemData*<br> |

#### Returns



### ShieldAdvantage(data)

Returns the calculated shield advantage.

| Name | Description |
| ---- | ----------- |
| data | *KuroganeHammer.Data.Core.Calculations.ShieldAdvantageProblemData*<br> |

#### Returns



### ShieldStunNormal(damage)

Returns the calculated Normal Shield stun.

| Name | Description |
| ---- | ----------- |
| damage | *System.Double*<br> |

#### Returns



### ShieldStunPowerShield(damage)

Returns the calculated Power shielded Shield stun.

| Name | Description |
| ---- | ----------- |
| damage | *System.Double*<br> |

#### Returns



### ShieldStunPowerShieldProjectile(damage)

Returns the calculated Power shielded projectile Shield stun.

| Name | Description |
| ---- | ----------- |
| damage | *System.Double*<br> |

#### Returns



### ShieldStunProjectile(damage)

Returns the calculated Projectile Shield stun.

| Name | Description |
| ---- | ----------- |
| damage | *System.Double*<br> |

#### Returns



### SmashCharge(data)

Returns the calculated Smash charge frames.

| Name | Description |
| ---- | ----------- |
| data | *KuroganeHammer.Data.Core.Calculations.SmashChargeProblemData*<br> |

#### Returns



### TrainingModeKnockback(data)

Returns the knockback as if in training mode.

| Name | Description |
| ---- | ----------- |
| data | *KuroganeHammer.Data.Core.Calculations.TrainingModeKnockbackProblemData*<br> |

#### Returns



### VersusModeKnockback(data)

Returns the knockback as if in versus mode.

| Name | Description |
| ---- | ----------- |
| data | *KuroganeHammer.Data.Core.Calculations.VersusModeKnockbackProblemData*<br> |

#### Returns




## ControllerInput

ControllerInput used. Typically used with mashing out or determining grab duration.

### Button

Using buttons = 14.3

### LStick

Using the Left stick = 8.0


## CrouchingModifier

Whether or not the attacker is crouching. Might be able to be a bool in the future.

### Crouching

Is Crouching = 0.67

### NotCrouching

Is not crouching = 1.0


## ElectricModifier

Whether or not the attack is electric. Depending on whether or not more factors come out for this in the future it can be a bool instead.

### ElectricAttack

An electric attack = 1.5

### NormalAttack

A normal, non-elemental attack = 1.0


## HitboxOptions

Determines which hitbox is having data resolved in the equation. Really important at the public request level in the api. Otherwise it would be nightmare to act on all of them.

### Fifth

Fifth hitbox

### First

First hitbox.

### Fourth

Fourth hitbox

### Second

Second hitbox

### Third

Third hitbox


## ModifierHelper

Small helper class to get the <a href="#modifiervalueattribute">ModifierValueAttribute</a> data from an <a href="#system.enum">System.Enum</a>.

### GetModifierValue(modifier)

Get the value of the <a href="#modifiervalueattribute">ModifierValueAttribute</a> if it exists.

| Name | Description |
| ---- | ----------- |
| modifier | *System.Enum*<br> |

#### Returns




## Modifiers

What the attack victim is doing when hit.

### ChargingSmash

Charging a smash attack = 1.2

### CrouchCancelling

Crouching = 0.85

### GroundedMeteor

Grounded Meteor = 0.8

### Standing

Just standing = 1.0


## ModifierValueAttribute

Used to contain the actual value being used in the Core enum modifiers.

### Constructor(value)

Create a new <a href="#modifiervalueattribute">ModifierValueAttribute</a> using the passed in value.

| Name | Description |
| ---- | ----------- |
| value | *System.Double*<br> |

### Value

The value of the modifier used in calculations.


## PikminGrabControllerInput

Controller input used when dealing with Pikmin grab duration.

### Button

Using buttons = 12.5

### LStick

Left stick = 7.0


## ShieldAdvantageModifier

The type of shield advantage.

### ProjectileNotHitlag

From projectile.

### Regular

Default.


## SmashChargeModifier

The smash charge modifier. Default is for holding a standard charge smash rather than no charge smash.

### Default

Default = 150.

### MegamanFSmash

Megaman's forward smash = 86.


## StaleMoveNegationMultipler

The staleness of a move. The higher the level the more stale the move is.

### S1

S1 = 8.0

### S2

S2 = 7.594

### S3

S3 = 6.782

### S4

S4 = 6.028

### S5

S5 = 5.274

### S6

S6 = 4.462

### S7

S7 = 3.766

### S8

S8 = 2.954

### S9

S9 = 2.2
