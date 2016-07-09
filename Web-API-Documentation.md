# FrannHammer.Api

<table>
<tbody>
<tr>
<td><a href="#anglescontroller">AnglesController</a></td>
<td><a href="#basedamagescontroller">BaseDamagesController</a></td>
</tr>
<tr>
<td><a href="#calculatorcontroller">CalculatorController</a></td>
<td><a href="#characterattributescontroller">CharacterAttributesController</a></td>
</tr>
<tr>
<td><a href="#characterattributetypescontroller">CharacterAttributeTypesController</a></td>
<td><a href="#characterscontroller">CharactersController</a></td>
</tr>
<tr>
<td><a href="#hitboxescontroller">HitboxesController</a></td>
<td><a href="#knockbackgrowthscontroller">KnockbackGrowthsController</a></td>
</tr>
<tr>
<td><a href="#movementscontroller">MovementsController</a></td>
<td><a href="#movescontroller">MovesController</a></td>
</tr>
<tr>
<td><a href="#notationscontroller">NotationsController</a></td>
<td><a href="#smashattributetypescontroller">SmashAttributeTypesController</a></td>
</tr>
<tr>
<td><a href="#throwscontroller">ThrowsController</a></td>
<td><a href="#throwtypescontroller">ThrowTypesController</a></td>
</tr>
</tbody>
</table>

### FrannHammer.Api.Controllers.AccountController.ChangePassword(model)

Change a user's password.

| Name | Description |
| ---- | ----------- |
| model | *FrannHammer.Models.ChangePasswordBindingModel*<br> |

#### Returns



### FrannHammer.Api.Controllers.AccountController.GetUser(id)

Get a specific user.

| Name | Description |
| ---- | ----------- |
| id | *System.String*<br> |

#### Returns



### FrannHammer.Api.Controllers.AccountController.GetUsers

Get all users.

#### Returns



### FrannHammer.Api.Controllers.AccountController.Register(model)

Register a brand new user.

| Name | Description |
| ---- | ----------- |
| model | *FrannHammer.Models.RegisterBindingModel*<br> |

#### Returns



### FrannHammer.Api.Controllers.AccountController.RemoveLogin(model)

Remove the ability for a user to login.

| Name | Description |
| ---- | ----------- |
| model | *FrannHammer.Models.RemoveLoginBindingModel*<br> |

#### Returns




## AnglesController

Handles operations dealing with <a href="#frannhammer.models.angle">FrannHammer.Models.Angle</a>s.

### Constructor(context)

Create a new <a href="#anglescontroller">AnglesController</a> to interact with the server using a specific <a href="#frannhammer.api.models.iapplicationdbcontext">FrannHammer.Api.Models.IApplicationDbContext</a>

| Name | Description |
| ---- | ----------- |
| context | *FrannHammer.Api.Models.IApplicationDbContext*<br> |

### DeleteAngle(id)

Delete a <a href="#frannhammer.models.angle">FrannHammer.Models.Angle</a>.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |

#### Returns



### GetAngle(id)

Get a specific <a href="#frannhammer.models.angledto">FrannHammer.Models.AngleDto</a>s details.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |

#### Returns



### GetAngles

Get all <a href="#frannhammer.models.angledto">FrannHammer.Models.AngleDto</a>s.

#### Returns



### PostAngle(dto)

Create a new <a href="#frannhammer.models.angledto">FrannHammer.Models.AngleDto</a>.

| Name | Description |
| ---- | ----------- |
| dto | *FrannHammer.Models.AngleDto*<br> |

#### Returns



### PutAngle(id, dto)

Update a <a href="#frannhammer.models.angledto">FrannHammer.Models.AngleDto</a>.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |
| dto | *FrannHammer.Models.AngleDto*<br> |

#### Returns




## BaseDamagesController

Handles operations dealing with <a href="#frannhammer.models.basedamage">FrannHammer.Models.BaseDamage</a>s.

### Constructor(context)

Create a new <a href="#basedamagescontroller">BaseDamagesController</a> to interact with the server using a specific <a href="#frannhammer.api.models.iapplicationdbcontext">FrannHammer.Api.Models.IApplicationDbContext</a>

| Name | Description |
| ---- | ----------- |
| context | *FrannHammer.Api.Models.IApplicationDbContext*<br> |

### DeleteBaseDamage(id)

Delete a <a href="#frannhammer.models.basedamage">FrannHammer.Models.BaseDamage</a>.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |

#### Returns



### GetBaseDamage(id)

Get a specific <a href="#frannhammer.models.basedamagedto">FrannHammer.Models.BaseDamageDto</a>s details.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |

#### Returns



### GetBaseDamages

Get all <a href="#frannhammer.models.basedamagedto">FrannHammer.Models.BaseDamageDto</a>s.

#### Returns



### PostBaseDamage(dto)

Create a new <a href="#frannhammer.models.basedamagedto">FrannHammer.Models.BaseDamageDto</a>.

| Name | Description |
| ---- | ----------- |
| dto | *FrannHammer.Models.BaseDamageDto*<br> |

#### Returns



### PutBaseDamage(id, dto)

Update a <a href="#frannhammer.models.basedamagedto">FrannHammer.Models.BaseDamageDto</a>.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |
| dto | *FrannHammer.Models.BaseDamageDto*<br> |

#### Returns




## CalculatorController

Controller used for calculating data off of character attributes and properties such as moves.

### Constructor(context)

Creates a <a href="#calculatorcontroller">CalculatorController</a> with the specified <a href="#frannhammer.api.models.applicationdbcontext">FrannHammer.Api.Models.ApplicationDbContext</a>.

| Name | Description |
| ---- | ----------- |
| context | *FrannHammer.Api.Models.ApplicationDbContext*<br> |


## CharacterAttributesController

Handles all individual <a href="#frannhammer.models.characterattribute">FrannHammer.Models.CharacterAttribute</a> operations.

### Constructor(FrannHammer.Api.Models.ApplicationDbContext)

Create a new <a href="#frannhammer.models.characterattribute">FrannHammer.Models.CharacterAttribute</a> controller to interact with the server using a specific <a href="#frannhammer.api.models.applicationdbcontext">FrannHammer.Api.Models.ApplicationDbContext</a>.

### DeleteCharacterAttribute(id)

Delete a <a href="#frannhammer.models.characterattribute">FrannHammer.Models.CharacterAttribute</a>.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |

#### Returns



### GetCharacterAttribute(id)

Get a specific <a href="#frannhammer.models.characterattribute">FrannHammer.Models.CharacterAttribute</a> by its id.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |

#### Returns



### GetCharacterAttributes

Get all <a href="#frannhammer.models.characterattribute">FrannHammer.Models.CharacterAttribute</a>s.

#### Returns



### PostCharacterAttribute(dto)

Create a new <a href="#frannhammer.models.characterattribute">FrannHammer.Models.CharacterAttribute</a>.

| Name | Description |
| ---- | ----------- |
| dto | *FrannHammer.Models.CharacterAttributeDto*<br> |

#### Returns



### PutCharacterAttribute(id, dto)

Update a <a href="#frannhammer.models.characterattribute">FrannHammer.Models.CharacterAttribute</a>

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |
| dto | *FrannHammer.Models.CharacterAttributeDto*<br> |

#### Returns




## CharacterAttributeTypesController

Handles the backing types of <a href="#frannhammer.models.characterattribute">FrannHammer.Models.CharacterAttribute</a>s.

### Constructor(context)

Create a new <a href="#characterattributetypescontroller">CharacterAttributeTypesController</a> using a specific <a href="#frannhammer.api.models.applicationdbcontext">FrannHammer.Api.Models.ApplicationDbContext</a>.

| Name | Description |
| ---- | ----------- |
| context | *FrannHammer.Api.Models.ApplicationDbContext*<br> |

### DeleteCharacterAttributeType(id)

Delete a <a href="#frannhammer.models.characterattributetype">FrannHammer.Models.CharacterAttributeType</a>.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |

#### Returns



### GetCharacterAttributeType(id)

Get a specific <a href="#frannhammer.models.characterattributetype">FrannHammer.Models.CharacterAttributeType</a>s details.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |

#### Returns



### GetCharacterAttributeTypes

Get all of the <a href="#frannhammer.models.characterattributetype">FrannHammer.Models.CharacterAttributeType</a> details.

#### Returns



### PostCharacterAttributeType(dto)

Create a new <a href="#frannhammer.models.characterattributetype">FrannHammer.Models.CharacterAttributeType</a>.

| Name | Description |
| ---- | ----------- |
| dto | *FrannHammer.Models.CharacterAttributeTypeDto*<br> |

#### Returns



### PutCharacterAttributeType(id, dto)

Update a <a href="#frannhammer.models.characterattributetype">FrannHammer.Models.CharacterAttributeType</a>.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |
| dto | *FrannHammer.Models.CharacterAttributeTypeDto*<br> |

#### Returns




## CharactersController

Handles server operations dealing with <a href="#frannhammer.models.character">FrannHammer.Models.Character</a>s.

### Constructor(context)

Create a new <a href="#characterscontroller">CharactersController</a> to interact with the server using a specific <a href="#frannhammer.api.models.applicationdbcontext">FrannHammer.Api.Models.ApplicationDbContext</a>

| Name | Description |
| ---- | ----------- |
| context | *FrannHammer.Api.Models.IApplicationDbContext*<br> |

### DeleteCharacter(id)

Delete a <a href="#frannhammer.models.character">FrannHammer.Models.Character</a>.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |

#### Returns



### GetCharacter(id)

Get a specific <a href="#frannhammer.models.characterdto">FrannHammer.Models.CharacterDto</a>s details.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |

#### Returns



### GetCharacterAttributesForCharacter(id)

Get all the <a href="#frannhammer.models.characterattribute">FrannHammer.Models.CharacterAttribute</a>s of a specific <a href="#frannhammer.models.character">FrannHammer.Models.Character</a>. These will be returned as <a href="#frannhammer.models.characterattributedto">FrannHammer.Models.CharacterAttributeDto</a>s.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |

#### Returns



### GetCharacterByName(name)

Get a specific <a href="#frannhammer.models.characterdto">FrannHammer.Models.CharacterDto</a>s details by their name.

| Name | Description |
| ---- | ----------- |
| name | *System.String*<br> |

#### Returns



### GetCharacterMoveAngles(id)

Get all the <a href="#frannhammer.models.angle">FrannHammer.Models.Angle</a>s of a specific <a href="#frannhammer.models.character">FrannHammer.Models.Character</a>'s moves.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |

#### Returns



### GetCharacterMoveBaseDamages(id)

Get all the <a href="#frannhammer.models.basedamage">FrannHammer.Models.BaseDamage</a>s of a specific <a href="#frannhammer.models.character">FrannHammer.Models.Character</a>'s moves.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |

#### Returns



### GetCharacterMoveHitboxes(id)

Get all the <a href="#frannhammer.models.hitbox">FrannHammer.Models.Hitbox</a>es of a specific <a href="#frannhammer.models.character">FrannHammer.Models.Character</a>'s moves.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |

#### Returns



### GetCharacterMoveKnockbackGrowths(id)

Get all the <a href="#frannhammer.models.knockbackgrowth">FrannHammer.Models.KnockbackGrowth</a>es of a specific <a href="#frannhammer.models.character">FrannHammer.Models.Character</a>'s moves.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |

#### Returns



### GetCharacters

Get all of the <a href="#frannhammer.models.characterdto">FrannHammer.Models.CharacterDto</a> details.

#### Returns



### GetMovementsForCharacter(id)

Get all the <a href="#frannhammer.models.movement">FrannHammer.Models.Movement</a> data for a specific <a href="#frannhammer.models.character">FrannHammer.Models.Character</a>

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |

#### Returns



### GetMovesForCharacter(id)

Get all the <a href="#frannhammer.models.move">FrannHammer.Models.Move</a> data for a specific <a href="#frannhammer.models.character">FrannHammer.Models.Character</a>.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |

#### Returns



### GetThrowsForCharacter(id)

Get all the <a href="#frannhammer.models.throw">FrannHammer.Models.Throw</a>s for the specific <a href="#frannhammer.models.character">FrannHammer.Models.Character</a>.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |

#### Returns



### PostCharacter(dto)

Create a new <a href="#frannhammer.models.characterdto">FrannHammer.Models.CharacterDto</a>.

| Name | Description |
| ---- | ----------- |
| dto | *FrannHammer.Models.CharacterDto*<br> |

#### Returns



### PutCharacter(id, dto)

Update a <a href="#frannhammer.models.characterdto">FrannHammer.Models.CharacterDto</a>.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |
| dto | *FrannHammer.Models.CharacterDto*<br> |

#### Returns




## HitboxesController

Handles operations dealing with <a href="#frannhammer.models.hitbox">FrannHammer.Models.Hitbox</a>s.

### Constructor(context)

Create a new <a href="#hitboxescontroller">HitboxesController</a> to interact with the server using a specific <a href="#frannhammer.api.models.iapplicationdbcontext">FrannHammer.Api.Models.IApplicationDbContext</a>

| Name | Description |
| ---- | ----------- |
| context | *FrannHammer.Api.Models.IApplicationDbContext*<br> |

### DeleteHitbox(id)

Delete a <a href="#frannhammer.models.hitbox">FrannHammer.Models.Hitbox</a>.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |

#### Returns



### GetHitbox(id)

Get a specific <a href="#frannhammer.models.hitboxdto">FrannHammer.Models.HitboxDto</a>s details.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |

#### Returns



### GetHitboxes

Get all <a href="#frannhammer.models.hitboxdto">FrannHammer.Models.HitboxDto</a>s.

#### Returns



### PostHitbox(dto)

Create a new <a href="#frannhammer.models.hitboxdto">FrannHammer.Models.HitboxDto</a>.

| Name | Description |
| ---- | ----------- |
| dto | *FrannHammer.Models.HitboxDto*<br> |

#### Returns



### PutHitbox(id, dto)

Update a <a href="#frannhammer.models.hitboxdto">FrannHammer.Models.HitboxDto</a>.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |
| dto | *FrannHammer.Models.HitboxDto*<br> |

#### Returns




## KnockbackGrowthsController

Handles operations dealing with <a href="#frannhammer.models.knockbackgrowth">FrannHammer.Models.KnockbackGrowth</a>s.

### Constructor(context)

Create a new <a href="#knockbackgrowthscontroller">KnockbackGrowthsController</a> to interact with the server using a specific <a href="#frannhammer.api.models.iapplicationdbcontext">FrannHammer.Api.Models.IApplicationDbContext</a>

| Name | Description |
| ---- | ----------- |
| context | *FrannHammer.Api.Models.IApplicationDbContext*<br> |

### DeleteKnockbackGrowth(id)

Delete a <a href="#frannhammer.models.knockbackgrowth">FrannHammer.Models.KnockbackGrowth</a>.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |

#### Returns



### GetKnockbackGrowth(id)

Get a specific <a href="#frannhammer.models.knockbackgrowthdto">FrannHammer.Models.KnockbackGrowthDto</a>s details.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |

#### Returns



### GetKnockbackGrowths

Get all <a href="#frannhammer.models.knockbackgrowthdto">FrannHammer.Models.KnockbackGrowthDto</a>s.

#### Returns



### PostKnockbackGrowth(dto)

Create a new <a href="#frannhammer.models.knockbackgrowthdto">FrannHammer.Models.KnockbackGrowthDto</a>.

| Name | Description |
| ---- | ----------- |
| dto | *FrannHammer.Models.KnockbackGrowthDto*<br> |

#### Returns



### PutKnockbackGrowth(id, dto)

Update a <a href="#frannhammer.models.knockbackgrowthdto">FrannHammer.Models.KnockbackGrowthDto</a>.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |
| dto | *FrannHammer.Models.KnockbackGrowthDto*<br> |

#### Returns




## MovementsController

Handles server operations dealing with <a href="#frannhammer.models.movement">FrannHammer.Models.Movement</a>s.

### DeleteMovement(id)

Delete a <a href="#frannhammer.models.movement">FrannHammer.Models.Movement</a>.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |

#### Returns



### GetMovement(id)

Get a specific <a href="#frannhammer.models.movement">FrannHammer.Models.Movement</a>.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |

#### Returns



### GetMovementsByName(name)

Get all of the <a href="#frannhammer.models.movement">FrannHammer.Models.Movement</a> data that is a specific name.

| Name | Description |
| ---- | ----------- |
| name | *System.String*<br> |

#### Returns



### PostMovement(dto)

Create a new <a href="#frannhammer.models.movement">FrannHammer.Models.Movement</a>.

| Name | Description |
| ---- | ----------- |
| dto | *FrannHammer.Models.MovementDto*<br> |

#### Returns



### PutMovement(id, dto)

Update a specific <a href="#frannhammer.models.movement">FrannHammer.Models.Movement</a>.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |
| dto | *FrannHammer.Models.MovementDto*<br> |

#### Returns




## MovesController

Handles server operations dealing with <a href="#frannhammer.models.move">FrannHammer.Models.Move</a>s.

### DeleteMove(id)

Delete a <a href="#frannhammer.models.move">FrannHammer.Models.Move</a>.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |

#### Returns



### GetMove(id)

Get a specific <a href="#frannhammer.models.move">FrannHammer.Models.Move</a>.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |

#### Returns



### GetMovesByName(name)

Get all moves that have a specific name.

| Name | Description |
| ---- | ----------- |
| name | *System.String*<br> |

#### Returns



### PostMove(dto)

Create a new <a href="#frannhammer.models.move">FrannHammer.Models.Move</a>.

| Name | Description |
| ---- | ----------- |
| dto | *FrannHammer.Models.MoveDto*<br> |

#### Returns



### PutMove(id, dto)

Update a <a href="#frannhammer.models.move">FrannHammer.Models.Move</a>.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |
| dto | *FrannHammer.Models.MoveDto*<br> |

#### Returns




## NotationsController

Handles operations dealing with <a href="#frannhammer.models.notation">FrannHammer.Models.Notation</a>s.

### Constructor(context)

Create a new <a href="#notationscontroller">NotationsController</a> to interact with the server using a specific <a href="#frannhammer.api.models.applicationdbcontext">FrannHammer.Api.Models.ApplicationDbContext</a>

| Name | Description |
| ---- | ----------- |
| context | *FrannHammer.Api.Models.ApplicationDbContext*<br> |

### DeleteNotation(id)

Delete a <a href="#frannhammer.models.notation">FrannHammer.Models.Notation</a>.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |

#### Returns



### GetNotation(id)

Get a specific <a href="#frannhammer.models.notation">FrannHammer.Models.Notation</a>s details.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |

#### Returns



### GetNotations

Get all <a href="#frannhammer.models.notation">FrannHammer.Models.Notation</a>s.

#### Returns



### PostNotation(notation)

Create a new <a href="#frannhammer.models.notation">FrannHammer.Models.Notation</a>.

| Name | Description |
| ---- | ----------- |
| notation | *FrannHammer.Models.Notation*<br> |

#### Returns



### PutNotation(id, notation)

Update a <a href="#frannhammer.models.notation">FrannHammer.Models.Notation</a>.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |
| notation | *FrannHammer.Models.Notation*<br> |

#### Returns



### FrannHammer.Api.Controllers.RolesController.AddUserToRole(model)

Add a user to a role via <a href="#frannhammer.models.usertorolemodel">FrannHammer.Models.UserToRoleModel</a>.

| Name | Description |
| ---- | ----------- |
| model | *FrannHammer.Models.UserToRoleModel*<br> |

#### Returns



### FrannHammer.Api.Controllers.RolesController.RemoveUserFromRole(model)

Removes a user from the role specified in the passed in <a href="#frannhammer.models.usertorolemodel">FrannHammer.Models.UserToRoleModel</a>.

| Name | Description |
| ---- | ----------- |
| model | *FrannHammer.Models.UserToRoleModel*<br> |

#### Returns




## SmashAttributeTypesController

Handles the more broad types that can be assigned to other metadata in the Db.

### DeleteSmashAttributeType(id)

Delete an existing <a href="#frannhammer.models.smashattributetype">FrannHammer.Models.SmashAttributeType</a>.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |

#### Returns



### GetAllCharacterAttributeOfSmashAttributeType(id)

Get back all of the <a href="#frannhammer.models.smashattributetype">FrannHammer.Models.SmashAttributeType</a>s of a specific id as <a href="#frannhammer.models.characterattribute">FrannHammer.Models.CharacterAttribute</a> objects. This call parses the returned <a href="#frannhammer.models.characterattribute">FrannHammer.Models.CharacterAttribute</a>s into <a href="#frannhammer.models.dtos.characterattributerowdto">FrannHammer.Models.DTOs.CharacterAttributeRowDto</a>, similar to how they are displayed on KuroganeHammer.com.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |

#### Returns



### GetSmashAttributeType(id)

Get a specific <a href="#frannhammer.models.smashattributetype">FrannHammer.Models.SmashAttributeType</a>.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |

#### Returns



### GetSmashAttributeTypes

Get all of the stored <a href="#frannhammer.models.smashattributetype">FrannHammer.Models.SmashAttributeType</a>s.

#### Returns



### PostSmashAttributeType(dto)

Create a new <a href="#frannhammer.models.smashattributetype">FrannHammer.Models.SmashAttributeType</a>.

| Name | Description |
| ---- | ----------- |
| dto | *FrannHammer.Models.SmashAttributeTypeDto*<br> |

#### Returns



### PutSmashAttributeType(id, dto)

Update an existing <a href="#frannhammer.models.smashattributetype">FrannHammer.Models.SmashAttributeType</a>.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |
| dto | *FrannHammer.Models.SmashAttributeTypeDto*<br> |

#### Returns




## ThrowsController

Handles operations dealing with <a href="#frannhammer.models.throw">FrannHammer.Models.Throw</a>s.

### Constructor(context)

Create a new <a href="#throwscontroller">ThrowsController</a> to interact with the server using a specific <a href="#frannhammer.api.models.iapplicationdbcontext">FrannHammer.Api.Models.IApplicationDbContext</a>

| Name | Description |
| ---- | ----------- |
| context | *FrannHammer.Api.Models.IApplicationDbContext*<br> |

### DeleteThrow(id)

Delete a <a href="#frannhammer.models.throw">FrannHammer.Models.Throw</a>.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |

#### Returns



### GetThrow(id)

Get a specific <a href="#frannhammer.models.throwdto">FrannHammer.Models.ThrowDto</a>s details.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |

#### Returns



### GetThrows

Get all <a href="#frannhammer.models.throwdto">FrannHammer.Models.ThrowDto</a>s.

#### Returns



### PostThrow(dto)

Create a new <a href="#frannhammer.models.throwdto">FrannHammer.Models.ThrowDto</a>.

| Name | Description |
| ---- | ----------- |
| dto | *FrannHammer.Models.ThrowDto*<br> |

#### Returns



### PutThrow(id, dto)

Update a <a href="#frannhammer.models.throwdto">FrannHammer.Models.ThrowDto</a>.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |
| dto | *FrannHammer.Models.ThrowDto*<br> |

#### Returns




## ThrowTypesController

Handles operations dealing with <a href="#frannhammer.models.throwtype">FrannHammer.Models.ThrowType</a>s.

### Constructor(context)

Create a new <a href="#throwtypescontroller">ThrowTypesController</a> to interact with the server using a specific <a href="#frannhammer.api.models.iapplicationdbcontext">FrannHammer.Api.Models.IApplicationDbContext</a>

| Name | Description |
| ---- | ----------- |
| context | *FrannHammer.Api.Models.IApplicationDbContext*<br> |

### DeleteThrowType(id)

Delete a <a href="#frannhammer.models.throwtypedto">FrannHammer.Models.ThrowTypeDto</a>.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |

#### Returns



### GetThrowType(id)

Get a specific <a href="#frannhammer.models.throw">FrannHammer.Models.Throw</a>s details.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |

#### Returns



### GetThrowTypes

Get all <a href="#frannhammer.models.throw">FrannHammer.Models.Throw</a>s.

#### Returns



### PostThrowType(throwTypeDto)

Create a new <a href="#frannhammer.models.throwtype">FrannHammer.Models.ThrowType</a>.

| Name | Description |
| ---- | ----------- |
| throwTypeDto | *FrannHammer.Models.ThrowTypeDto*<br> |

#### Returns



### PutThrowType(id, throwType)

Update a <a href="#frannhammer.models.throwtype">FrannHammer.Models.ThrowType</a>.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |
| throwType | *FrannHammer.Models.ThrowTypeDto*<br> |

#### Returns


