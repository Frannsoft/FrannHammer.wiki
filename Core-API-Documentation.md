# FrannHammer.Core

<table>
<tbody>
<tr>
<td><a href="#calculator">Calculator</a></td>
<td><a href="#accountrequest">AccountRequest</a></td>
</tr>
<tr>
<td><a href="#characterrequest">CharacterRequest</a></td>
</tr>
</tbody>
</table>


## Calculator

Handles all calculations dealing with actionable move data.

### GrabDuration(data)

Returns the calculated grab duration frames.

| Name | Description |
| ---- | ----------- |
| data | *FrannHammer.Models.GrabDurationProblemData*<br> |

#### Returns



### Hitlag(data)

Returns the calculated Hitlag.

| Name | Description |
| ---- | ----------- |
| data | *FrannHammer.Models.HitlagProblemData*<br> |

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
| data | *FrannHammer.Models.LedgeIntangiblityProblemData*<br> |

#### Returns



### PikminGrabDuration(data)

Returns the calculated Pikmin grab durations frames.

| Name | Description |
| ---- | ----------- |
| data | *FrannHammer.Models.PikminGrabDurationProblemData*<br> |

#### Returns



### Rage(data)

Returns the calculated rage.

| Name | Description |
| ---- | ----------- |
| data | *FrannHammer.Models.RageProblemData*<br> |

#### Returns



### ShieldAdvantage(data)

Returns the calculated shield advantage.

| Name | Description |
| ---- | ----------- |
| data | *FrannHammer.Models.ShieldAdvantageProblemData*<br> |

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
| data | *FrannHammer.Models.SmashChargeProblemData*<br> |

#### Returns



### TrainingModeKnockback(data)

Returns the knockback as if in training mode.

| Name | Description |
| ---- | ----------- |
| data | *FrannHammer.Models.TrainingModeKnockbackProblemData*<br> |

#### Returns



### VersusModeKnockback(data)

Returns the knockback as if in versus mode.

| Name | Description |
| ---- | ----------- |
| data | *FrannHammer.Models.VersusModeKnockbackProblemData*<br> |

#### Returns




## AccountRequest

Assists with creating calls to the Account API methods.


## CharacterRequest

Assists with creating Character API methods.
