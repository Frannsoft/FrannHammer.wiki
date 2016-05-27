# KuroganeHammer.Data.Api

The main API to be consumed.  More information and live help docs on this can be found at: http://admin.kuroganehammer.com/swagger

### KuroganeHammer.Data.Api.Controllers.AccountController.ChangePassword(model)

Change a user's password.

| Name | Description |
| ---- | ----------- |
| model | *KuroganeHammer.Data.Api.Models.ChangePasswordBindingModel*<br> |

#### Returns



### KuroganeHammer.Data.Api.Controllers.AccountController.GetUser(id)

Get a specific user.

| Name | Description |
| ---- | ----------- |
| id | *System.String*<br> |

#### Returns



### KuroganeHammer.Data.Api.Controllers.AccountController.GetUsers

Get all users.

#### Returns



### KuroganeHammer.Data.Api.Controllers.AccountController.Register(model)

Register a brand new user.

| Name | Description |
| ---- | ----------- |
| model | *KuroganeHammer.Data.Api.Models.RegisterBindingModel*<br> |

#### Returns



### KuroganeHammer.Data.Api.Controllers.AccountController.RemoveLogin(model)

Remove the ability for a user to login.

| Name | Description |
| ---- | ----------- |
| model | *KuroganeHammer.Data.Api.Models.RemoveLoginBindingModel*<br> |

#### Returns




## CalculatorController

Controller used for calculating data off of character attributes and properties such as moves.

### Constructor

Creates a <a href="#calculatorcontroller">CalculatorController</a> with the default <a href="#kuroganehammer.data.api.models.applicationdbcontext">KuroganeHammer.Data.Api.Models.ApplicationDbContext</a>.

### Constructor(context)

Creates a <a href="#calculatorcontroller">CalculatorController</a> with the specified <a href="#kuroganehammer.data.api.models.applicationdbcontext">KuroganeHammer.Data.Api.Models.ApplicationDbContext</a>.

| Name | Description |
| ---- | ----------- |
| context | *KuroganeHammer.Data.Api.Models.ApplicationDbContext*<br> |

### PostMoveShieldStunNormal(model)

Calculate the Normal Shield stun of a specific character's move.

| Name | Description |
| ---- | ----------- |
| model | *KuroganeHammer.Data.Api.Models.CalculatorMoveModel*<br> |

#### Returns



### PostMoveVsKnockback(model)

Calculate Vs mode knockback of a specific character's move.

| Name | Description |
| ---- | ----------- |
| model | *KuroganeHammer.Data.Api.Models.CalculatorMoveModel*<br> |

#### Returns



### PostRage(data)

Calculate Rage based on passed in data.

| Name | Description |
| ---- | ----------- |
| data | *KuroganeHammer.Data.Core.Calculations.RageProblemData*<br> |

#### Returns




## CharacterAttributesController

Handles all individual <a href="#kuroganehammer.data.api.models.characterattribute">KuroganeHammer.Data.Api.Models.CharacterAttribute</a> operations.

### Constructor

Create a new <a href="#kuroganehammer.data.api.models.characterattribute">KuroganeHammer.Data.Api.Models.CharacterAttribute</a> controller to interact with the server.

### Constructor(KuroganeHammer.Data.Api.Models.ApplicationDbContext)

Create a new <a href="#kuroganehammer.data.api.models.characterattribute">KuroganeHammer.Data.Api.Models.CharacterAttribute</a> controller to interact with the server using a specific <a href="#kuroganehammer.data.api.models.applicationdbcontext">KuroganeHammer.Data.Api.Models.ApplicationDbContext</a>.

### DeleteCharacterAttribute(id)

Delete a <a href="#kuroganehammer.data.api.models.characterattribute">KuroganeHammer.Data.Api.Models.CharacterAttribute</a>.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |

#### Returns



### GetCharacterAttribute(id)

Get a specific <a href="#kuroganehammer.data.api.models.characterattribute">KuroganeHammer.Data.Api.Models.CharacterAttribute</a> by its id.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |

#### Returns



### GetCharacterAttributes

Get all <a href="#kuroganehammer.data.api.models.characterattribute">KuroganeHammer.Data.Api.Models.CharacterAttribute</a>s.

#### Returns



### PostCharacterAttribute(characterAttribute)

Create a new <a href="#kuroganehammer.data.api.models.characterattribute">KuroganeHammer.Data.Api.Models.CharacterAttribute</a>.

| Name | Description |
| ---- | ----------- |
| characterAttribute | *KuroganeHammer.Data.Api.Models.CharacterAttribute*<br> |

#### Returns



### PutCharacterAttribute(id, characterAttribute)

Update a <a href="#kuroganehammer.data.api.models.characterattribute">KuroganeHammer.Data.Api.Models.CharacterAttribute</a>

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |
| characterAttribute | *KuroganeHammer.Data.Api.Models.CharacterAttribute*<br> |

#### Returns




## CharacterAttributeTypesController

Handles the backing types of <a href="#kuroganehammer.data.api.models.characterattribute">KuroganeHammer.Data.Api.Models.CharacterAttribute</a>s.

### Constructor

Create a new <a href="#characterattributetypescontroller">CharacterAttributeTypesController</a>.

### Constructor(context)

Create a new <a href="#characterattributetypescontroller">CharacterAttributeTypesController</a> using a specific <a href="#kuroganehammer.data.api.models.applicationdbcontext">KuroganeHammer.Data.Api.Models.ApplicationDbContext</a>.

| Name | Description |
| ---- | ----------- |
| context | *KuroganeHammer.Data.Api.Models.ApplicationDbContext*<br> |

### DeleteCharacterAttributeType(id)

Delete a <a href="#kuroganehammer.data.api.models.characterattributetype">KuroganeHammer.Data.Api.Models.CharacterAttributeType</a>.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |

#### Returns



### GetCharacterAttributeType(id)

Get a specific <a href="#kuroganehammer.data.api.models.characterattributetype">KuroganeHammer.Data.Api.Models.CharacterAttributeType</a>s details.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |

#### Returns



### GetCharacterAttributeTypes

Get all of the <a href="#kuroganehammer.data.api.models.characterattributetype">KuroganeHammer.Data.Api.Models.CharacterAttributeType</a> details.

#### Returns



### PostCharacterAttributeType(characterAttributeType)

Create a new <a href="#kuroganehammer.data.api.models.characterattributetype">KuroganeHammer.Data.Api.Models.CharacterAttributeType</a>.

| Name | Description |
| ---- | ----------- |
| characterAttributeType | *KuroganeHammer.Data.Api.Models.CharacterAttributeType*<br> |

#### Returns



### PutCharacterAttributeType(id, characterAttributeType)

Update a <a href="#kuroganehammer.data.api.models.characterattributetype">KuroganeHammer.Data.Api.Models.CharacterAttributeType</a>.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |
| characterAttributeType | *KuroganeHammer.Data.Api.Models.CharacterAttributeType*<br> |

#### Returns




## CharactersController

Handles server operations dealing with <a href="#kuroganehammer.data.api.models.character">KuroganeHammer.Data.Api.Models.Character</a>s.

### Constructor

Create a new <a href="#characterscontroller">CharactersController</a> to interact with the server.

### Constructor(context)

Create a new <a href="#characterscontroller">CharactersController</a> to interact with the server using a specific <a href="#kuroganehammer.data.api.models.applicationdbcontext">KuroganeHammer.Data.Api.Models.ApplicationDbContext</a>

| Name | Description |
| ---- | ----------- |
| context | *KuroganeHammer.Data.Api.Models.ApplicationDbContext*<br> |

### DeleteCharacter(id)

Delete a <a href="#kuroganehammer.data.api.models.character">KuroganeHammer.Data.Api.Models.Character</a>.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |

#### Returns



### GetCharacter(id)

Get a specific <a href="#kuroganehammer.data.api.models.character">KuroganeHammer.Data.Api.Models.Character</a>s details.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |

#### Returns



### GetCharacters

Get all of the <a href="#kuroganehammer.data.api.models.character">KuroganeHammer.Data.Api.Models.Character</a> details.

#### Returns



### GetMovementsForCharacter(id)

Get all the <a href="#kuroganehammer.data.api.models.movement">KuroganeHammer.Data.Api.Models.Movement</a> data for a specific <a href="#kuroganehammer.data.api.models.character">KuroganeHammer.Data.Api.Models.Character</a>

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |

#### Returns



### GetMovesForCharacter(id)

Get all the <a href="#kuroganehammer.data.api.models.move">KuroganeHammer.Data.Api.Models.Move</a> data for a specific <a href="#kuroganehammer.data.api.models.character">KuroganeHammer.Data.Api.Models.Character</a>.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |

#### Returns



### PostCharacter(character)

Create a new <a href="#kuroganehammer.data.api.models.character">KuroganeHammer.Data.Api.Models.Character</a>.

| Name | Description |
| ---- | ----------- |
| character | *KuroganeHammer.Data.Api.Models.Character*<br> |

#### Returns



### PutCharacter(id, character)

Update a <a href="#kuroganehammer.data.api.models.character">KuroganeHammer.Data.Api.Models.Character</a>.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |
| character | *KuroganeHammer.Data.Api.Models.Character*<br> |

#### Returns



### KuroganeHammer.Data.Api.Controllers.MovementsController.DeleteMovement(id)

Delete a <a href="#kuroganehammer.data.api.models.movement">KuroganeHammer.Data.Api.Models.Movement</a>.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |

#### Returns



### KuroganeHammer.Data.Api.Controllers.MovementsController.GetMovement(id)

Get a specific <a href="#kuroganehammer.data.api.dtos.movementdto">KuroganeHammer.Data.Api.DTOs.MovementDto</a>.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |

#### Returns



### KuroganeHammer.Data.Api.Controllers.MovementsController.GetMovements

Get all movement data.

### KuroganeHammer.Data.Api.Controllers.MovementsController.GetMovementsByName(name)

Get all of the <a href="#kuroganehammer.data.api.dtos.movementdto">KuroganeHammer.Data.Api.DTOs.MovementDto</a> data that is a specific name.

| Name | Description |
| ---- | ----------- |
| name | *System.String*<br> |

#### Returns



### KuroganeHammer.Data.Api.Controllers.MovementsController.PostMovement(movement)

Create a new <a href="#kuroganehammer.data.api.models.movement">KuroganeHammer.Data.Api.Models.Movement</a>.

| Name | Description |
| ---- | ----------- |
| movement | *KuroganeHammer.Data.Api.Models.Movement*<br> |

#### Returns



### KuroganeHammer.Data.Api.Controllers.MovementsController.PutMovement(id, movement)

Update a specific <a href="#kuroganehammer.data.api.models.movement">KuroganeHammer.Data.Api.Models.Movement</a>.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |
| movement | *KuroganeHammer.Data.Api.Models.Movement*<br> |

#### Returns



### KuroganeHammer.Data.Api.Controllers.MovesController.DeleteMove(id)

Delete a <a href="#kuroganehammer.data.api.models.move">KuroganeHammer.Data.Api.Models.Move</a>.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |

#### Returns



### KuroganeHammer.Data.Api.Controllers.MovesController.GetMove(id)

Get a specific <a href="#kuroganehammer.data.api.dtos.movedto">KuroganeHammer.Data.Api.DTOs.MoveDto</a>.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |

#### Returns



### KuroganeHammer.Data.Api.Controllers.MovesController.GetMoves

Get all moves. Not sure if this is sticking around.

#### Returns



### KuroganeHammer.Data.Api.Controllers.MovesController.GetMovesByName(name)

Get all moves that have a specific name.

| Name | Description |
| ---- | ----------- |
| name | *System.String*<br> |

#### Returns



### KuroganeHammer.Data.Api.Controllers.MovesController.PostMove(move)

Create a new <a href="#kuroganehammer.data.api.models.move">KuroganeHammer.Data.Api.Models.Move</a>.

| Name | Description |
| ---- | ----------- |
| move | *KuroganeHammer.Data.Api.Models.Move*<br> |

#### Returns



### KuroganeHammer.Data.Api.Controllers.MovesController.PutMove(id, move)

Update a <a href="#kuroganehammer.data.api.models.move">KuroganeHammer.Data.Api.Models.Move</a>.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |
| move | *KuroganeHammer.Data.Api.Models.Move*<br> |

#### Returns




## NotationsController

Handles operations dealing with <a href="#kuroganehammer.data.api.models.notation">KuroganeHammer.Data.Api.Models.Notation</a>s.

### Constructor

Create a new <a href="#notationscontroller">NotationsController</a> to interact with the server.

### Constructor(context)

Create a new <a href="#notationscontroller">NotationsController</a> to interact with the server using a specific <a href="#kuroganehammer.data.api.models.applicationdbcontext">KuroganeHammer.Data.Api.Models.ApplicationDbContext</a>

| Name | Description |
| ---- | ----------- |
| context | *KuroganeHammer.Data.Api.Models.ApplicationDbContext*<br> |

### DeleteNotation(id)

Delete a <a href="#kuroganehammer.data.api.models.notation">KuroganeHammer.Data.Api.Models.Notation</a>.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |

#### Returns



### GetNotation(id)

Get a specific <a href="#kuroganehammer.data.api.models.notation">KuroganeHammer.Data.Api.Models.Notation</a>s details.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |

#### Returns



### GetNotations

Get all <a href="#kuroganehammer.data.api.models.notation">KuroganeHammer.Data.Api.Models.Notation</a>s.

#### Returns



### PostNotation(notation)

Create a new <a href="#kuroganehammer.data.api.models.notation">KuroganeHammer.Data.Api.Models.Notation</a>.

| Name | Description |
| ---- | ----------- |
| notation | *KuroganeHammer.Data.Api.Models.Notation*<br> |

#### Returns



### PutNotation(id, notation)

Update a <a href="#kuroganehammer.data.api.models.notation">KuroganeHammer.Data.Api.Models.Notation</a>.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |
| notation | *KuroganeHammer.Data.Api.Models.Notation*<br> |

#### Returns



### KuroganeHammer.Data.Api.Controllers.RolesController.AddUserToRole(model)

Add a user to a role via <a href="#kuroganehammer.data.api.models.usertorolemodel">KuroganeHammer.Data.Api.Models.UserToRoleModel</a>.

| Name | Description |
| ---- | ----------- |
| model | *KuroganeHammer.Data.Api.Models.UserToRoleModel*<br> |

#### Returns



### KuroganeHammer.Data.Api.Controllers.RolesController.RemoveUserFromRole(model)

Removes a user from the role specified in the passed in <a href="#kuroganehammer.data.api.models.usertorolemodel">KuroganeHammer.Data.Api.Models.UserToRoleModel</a>.

| Name | Description |
| ---- | ----------- |
| model | *KuroganeHammer.Data.Api.Models.UserToRoleModel*<br> |

#### Returns




## SmashAttributeTypesController

Handles the more broad types that can be assigned to other metadata in the DB.

### DeleteSmashAttributeType(id)

Delete an existing <a href="#kuroganehammer.data.api.models.smashattributetype">KuroganeHammer.Data.Api.Models.SmashAttributeType</a>.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |

#### Returns



### GetAllCharacterAttributeOfSmashAttributeType(id)

Get back all of the <a href="#kuroganehammer.data.api.models.smashattributetype">KuroganeHammer.Data.Api.Models.SmashAttributeType</a>s of a specific id as <a href="#kuroganehammer.data.api.models.characterattribute">KuroganeHammer.Data.Api.Models.CharacterAttribute</a> objects. This call parses the returned <a href="#kuroganehammer.data.api.models.characterattribute">KuroganeHammer.Data.Api.Models.CharacterAttribute</a>s into <a href="#kuroganehammer.data.api.dtos.characterattributerowdto">KuroganeHammer.Data.Api.DTOs.CharacterAttributeRowDto</a>, similar to how they are displayed on KuroganeHammer.com.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |

#### Returns



### GetSmashAttributeType(id)

Get a specific <a href="#kuroganehammer.data.api.models.smashattributetype">KuroganeHammer.Data.Api.Models.SmashAttributeType</a>.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |

#### Returns



### GetSmashAttributeTypes

Get all of the stored <a href="#kuroganehammer.data.api.models.smashattributetype">KuroganeHammer.Data.Api.Models.SmashAttributeType</a>s.

#### Returns



### PostSmashAttributeType(smashAttributeType)

Create a new <a href="#kuroganehammer.data.api.models.smashattributetype">KuroganeHammer.Data.Api.Models.SmashAttributeType</a>.

| Name | Description |
| ---- | ----------- |
| smashAttributeType | *KuroganeHammer.Data.Api.Models.SmashAttributeType*<br> |

#### Returns



### PutSmashAttributeType(id, smashAttributeType)

Update an existing <a href="#kuroganehammer.data.api.models.smashattributetype">KuroganeHammer.Data.Api.Models.SmashAttributeType</a>.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |
| smashAttributeType | *KuroganeHammer.Data.Api.Models.SmashAttributeType*<br> |

#### Returns




## CharacterAttributeRowDto

Contains the concept of a 'row' of <a href="#kuroganehammer.data.api.models.characterattribute">KuroganeHammer.Data.Api.Models.CharacterAttribute</a> data. This is because each <a href="#kuroganehammer.data.api.models.characterattribute">KuroganeHammer.Data.Api.Models.CharacterAttribute</a> consists of a single attribute value rather than a row of attribute value that KH currently creates his attribute pages from. The way <a href="#kuroganehammer.data.api.models.characterattribute">KuroganeHammer.Data.Api.Models.CharacterAttribute</a>'s are stored in the DB means if the individual values brought back need to change in the future it's fairly straightforward to do so on the back and the frontend won't need to change as much (if at all).


## CalculatorMoveModel

Model used for performing calculations on character moves.

### AttackerDamagePercent

The damage percent the attacker has.

### CrouchingModifier

Whether or not the target being hit is crouching or otherwise. More details on this found at: http://kuroganehammer.com/Smash4/Formulas.

### ElectricModifier

What type of attack is being performed. More details on this found at: http://kuroganehammer.com/Smash4/Formulas.

### HitboxOption

The specific hitbox frames for this moves. Since some moves have multiple frames with multiple hitboxes, specify which hitbox data should be used.

### Modifiers

Whether or not the victim is doing something other than standing when hit. More details on this found at: http://kuroganehammer.com/Smash4/Formulas.

### MoveId

The Id of the Move in question.

### ShieldAdvantageModifier

Shield advantage modifier based on normal or projectile. More details on this found at: http://kuroganehammer.com/Smash4/Formulas.

### StaleMoveNegationMultiplier

The stale move negation level. More details on this found at: http://kuroganehammer.com/Smash4/Formulas. Default in no staleness on a move.

### TargetWeight

The weight of the target.

### VictimDamagePercent

The damage percent the target being hit has.
