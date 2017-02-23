# FrannHammer.Api

### If you are looking for how to use the api rather than seeing what it's made of go [here](https://github.com/Frannsoft/FrannHammer/wiki).

<table>
<tbody>
<tr>
<td><a href="#anglescontroller">AnglesController</a></td>
<td><a href="#basedamagescontroller">BaseDamagesController</a></td>
</tr>
<tr>
<td><a href="#baseknockbackscontroller">BaseKnockbacksController</a></td>
<td><a href="#calculatorcontroller">CalculatorController</a></td>
</tr>
<tr>
<td><a href="#characterattributescontroller">CharacterAttributesController</a></td>
<td><a href="#characterattributetypescontroller">CharacterAttributeTypesController</a></td>
</tr>
<tr>
<td><a href="#characterscontroller">CharactersController</a></td>
<td><a href="#firstactionableframescontroller">FirstActionableFramesController</a></td>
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
<td><a href="#setknockbackscontroller">SetKnockbacksController</a></td>
</tr>
<tr>
<td><a href="#smashattributetypescontroller">SmashAttributeTypesController</a></td>
<td><a href="#throwscontroller">ThrowsController</a></td>
</tr>
<tr>
<td><a href="#throwtypescontroller">ThrowTypesController</a></td>
<td><a href="#aihandleerrorattribute">AiHandleErrorAttribute</a></td>
</tr>
<tr>
<td><a href="#excludeddatafilter">ExcludedDataFilter</a></td>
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

### Constructor(metadataService)

Create a new <a href="#anglescontroller">AnglesController</a> to interact with the server.

| Name | Description |
| ---- | ----------- |
| metadataService | *FrannHammer.Services.IMetadataService*<br> |

### DeleteAngle(id)

Delete a <a href="#frannhammer.models.angle">FrannHammer.Models.Angle</a>.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |

#### Returns



### GetAngle(id, fields)

Get a specific <a href="#frannhammer.models.dtos.angledto">FrannHammer.Models.DTOs.AngleDto</a>s details.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |
| fields | *System.String*<br>Specify which specific pieces of the response model you need via comma-separated values. 
E.g., id,name to get back just the id and name.
 |

#### Returns



### GetAngles(fields)

Get all <a href="#frannhammer.models.dtos.angledto">FrannHammer.Models.DTOs.AngleDto</a>s.

| Name | Description |
| ---- | ----------- |
| fields | *System.String*<br>Specify which specific pieces of the response model you need via comma-separated values. 
E.g., id,name to get back just the id and name.
 |

#### Returns



### PostAngle(dto)

Create a new <a href="#frannhammer.models.dtos.angledto">FrannHammer.Models.DTOs.AngleDto</a>.

| Name | Description |
| ---- | ----------- |
| dto | *FrannHammer.Models.DTOs.AngleDto*<br> |

#### Returns



### PutAngle(id, dto)

Update a <a href="#frannhammer.models.dtos.angledto">FrannHammer.Models.DTOs.AngleDto</a>.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |
| dto | *FrannHammer.Models.DTOs.AngleDto*<br> |

#### Returns



### FrannHammer.Api.Controllers.BaseApiController.BuildContentResponse\`\`2(entity, fields)

Returns a content based response that is either a custom <a href="#system.dynamic.expandoobject">System.Dynamic.ExpandoObject</a> or an existing DTO depending on the passed in fields.

#### Type Parameters

- TEntity - 
- TDto - 

| Name | Description |
| ---- | ----------- |
| entity | *\`\`0*<br> |
| fields | *System.String*<br> |

#### Returns




## BaseDamagesController

Handles operations dealing with <a href="#frannhammer.models.basedamage">FrannHammer.Models.BaseDamage</a>s.

### Constructor(FrannHammer.Services.IMetadataService)

Create a new <a href="#basedamagescontroller">BaseDamagesController</a> to interact with the server.

### DeleteBaseDamage(id)

Delete a <a href="#frannhammer.models.basedamage">FrannHammer.Models.BaseDamage</a>.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |

#### Returns



### GetBaseDamage(id, fields)

Get a specific <a href="#frannhammer.models.dtos.basedamagedto">FrannHammer.Models.DTOs.BaseDamageDto</a>s details.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |
| fields | *System.String*<br>Specify which specific pieces of the response model you need via comma-separated values. 
E.g., id,name to get back just the id and name.
 |

#### Returns



### GetBaseDamages(fields)

Get all <a href="#frannhammer.models.dtos.basedamagedto">FrannHammer.Models.DTOs.BaseDamageDto</a>s.

| Name | Description |
| ---- | ----------- |
| fields | *System.String*<br>Specify which specific pieces of the response model you need via comma-separated values. 
E.g., id,name to get back just the id and name.
 |

#### Returns



### PostBaseDamage(dto)

Create a new <a href="#frannhammer.models.dtos.basedamagedto">FrannHammer.Models.DTOs.BaseDamageDto</a>.

| Name | Description |
| ---- | ----------- |
| dto | *FrannHammer.Models.DTOs.BaseDamageDto*<br> |

#### Returns



### PutBaseDamage(id, dto)

Update a <a href="#frannhammer.models.dtos.basedamagedto">FrannHammer.Models.DTOs.BaseDamageDto</a>.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |
| dto | *FrannHammer.Models.DTOs.BaseDamageDto*<br> |

#### Returns




## BaseKnockbacksController

Handles operations dealing with <a href="#frannhammer.models.baseknockback">FrannHammer.Models.BaseKnockback</a>s.

### Constructor(metadataService)

Create a new <a href="#baseknockbackscontroller">BaseKnockbacksController</a> to interact with the server.

| Name | Description |
| ---- | ----------- |
| metadataService | *FrannHammer.Services.IMetadataService*<br> |

### DeleteBaseKnockback(id)

Delete a <a href="#frannhammer.models.baseknockback">FrannHammer.Models.BaseKnockback</a>.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |

#### Returns



### GetBaseKnockback(id, fields)

Get a specific <a href="#frannhammer.models.dtos.baseknockbackdto">FrannHammer.Models.DTOs.BaseKnockbackDto</a>s details.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |
| fields | *System.String*<br>Specify which specific pieces of the response model you need via comma-separated values. 
E.g., id,name to get back just the id and name.
 |

#### Returns



### GetBaseKnockbacks(fields)

Get all <a href="#frannhammer.models.dtos.baseknockbackdto">FrannHammer.Models.DTOs.BaseKnockbackDto</a>s.

| Name | Description |
| ---- | ----------- |
| fields | *System.String*<br>Specify which specific pieces of the response model you need via comma-separated values. 
E.g., id,name to get back just the id and name.
 |

#### Returns



### PostBaseKnockback(dto)

Create a new <a href="#frannhammer.models.dtos.baseknockbackdto">FrannHammer.Models.DTOs.BaseKnockbackDto</a>.

| Name | Description |
| ---- | ----------- |
| dto | *FrannHammer.Models.DTOs.BaseKnockbackDto*<br> |

#### Returns



### PutBaseKnockback(id, dto)

Update a <a href="#frannhammer.models.dtos.baseknockbackdto">FrannHammer.Models.DTOs.BaseKnockbackDto</a>.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |
| dto | *FrannHammer.Models.DTOs.BaseKnockbackDto*<br> |

#### Returns




## CalculatorController

Controller used for calculating data off of character attributes and properties such as moves.

### Constructor(context)

Creates a <a href="#calculatorcontroller">CalculatorController</a> with the specified <a href="#frannhammer.services.applicationdbcontext">FrannHammer.Services.ApplicationDbContext</a>.

| Name | Description |
| ---- | ----------- |
| context | *FrannHammer.Services.ApplicationDbContext*<br> |


## CharacterAttributesController

Handles all individual <a href="#frannhammer.models.characterattribute">FrannHammer.Models.CharacterAttribute</a> operations.

### Constructor(FrannHammer.Services.IMetadataService)

Create a new <a href="#frannhammer.models.characterattribute">FrannHammer.Models.CharacterAttribute</a> controller to interact with the server.

### DeleteCharacterAttribute(id)

Delete a <a href="#frannhammer.models.characterattribute">FrannHammer.Models.CharacterAttribute</a>.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |

#### Returns



### GetCharacterAttribute(id, fields)

Get a specific <a href="#frannhammer.models.characterattribute">FrannHammer.Models.CharacterAttribute</a> by its id.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |
| fields | *System.String*<br>Specify which specific pieces of the response model you need via comma-separated values. 
E.g., id,name to get back just the id and name.
 |

#### Returns



### GetCharacterAttributeByName(name, fields)

Get a specific <a href="#frannhammer.models.characterattribute">FrannHammer.Models.CharacterAttribute</a> by its name.

| Name | Description |
| ---- | ----------- |
| name | *System.String*<br> |
| fields | *System.String*<br>Specify which specific pieces of the response model you need via comma-separated values. 
E.g., id,name to get back just the id and name.
 |

#### Returns



### GetCharacterAttributes(fields)

Get all <a href="#frannhammer.models.characterattribute">FrannHammer.Models.CharacterAttribute</a>s.

| Name | Description |
| ---- | ----------- |
| fields | *System.String*<br>Specify which specific pieces of the response model you need via comma-separated values. 
E.g., id,name to get back just the id and name.
 |

#### Returns



### PostCharacterAttribute(dto)

Create a new <a href="#frannhammer.models.characterattribute">FrannHammer.Models.CharacterAttribute</a>.

| Name | Description |
| ---- | ----------- |
| dto | *FrannHammer.Models.DTOs.CharacterAttributeDto*<br> |

#### Returns



### PutCharacterAttribute(id, dto)

Update a <a href="#frannhammer.models.characterattribute">FrannHammer.Models.CharacterAttribute</a>

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |
| dto | *FrannHammer.Models.DTOs.CharacterAttributeDto*<br> |

#### Returns




## CharacterAttributeTypesController

Handles the backing types of <a href="#frannhammer.models.characterattribute">FrannHammer.Models.CharacterAttribute</a>s.

### Constructor(metadataService)

Create a new <a href="#characterattributetypescontroller">CharacterAttributeTypesController</a>.

| Name | Description |
| ---- | ----------- |
| metadataService | *FrannHammer.Services.IMetadataService*<br> |

### DeleteCharacterAttributeType(id)

Delete a <a href="#frannhammer.models.characterattributetype">FrannHammer.Models.CharacterAttributeType</a>.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |

#### Returns



### GetCharacterAttributeType(id, fields)

Get a specific <a href="#frannhammer.models.characterattributetype">FrannHammer.Models.CharacterAttributeType</a>s details.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |
| fields | *System.String*<br>Specify which specific pieces of the response model you need via comma-separated values. 
E.g., id,name to get back just the id and name.
 |

#### Returns



### GetCharacterAttributeTypes(fields)

Get all of the <a href="#frannhammer.models.characterattributetype">FrannHammer.Models.CharacterAttributeType</a> details.

| Name | Description |
| ---- | ----------- |
| fields | *System.String*<br>Specify which specific pieces of the response model you need via comma-separated values. 
E.g., id,name to get back just the id and name.
 |

#### Returns



### PostCharacterAttributeType(dto)

Create a new <a href="#frannhammer.models.characterattributetype">FrannHammer.Models.CharacterAttributeType</a>.

| Name | Description |
| ---- | ----------- |
| dto | *FrannHammer.Models.DTOs.CharacterAttributeTypeDto*<br> |

#### Returns



### PutCharacterAttributeType(id, dto)

Update a <a href="#frannhammer.models.characterattributetype">FrannHammer.Models.CharacterAttributeType</a>.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |
| dto | *FrannHammer.Models.DTOs.CharacterAttributeTypeDto*<br> |

#### Returns




## CharactersController

Handles server operations dealing with <a href="#frannhammer.models.character">FrannHammer.Models.Character</a>s.

### Constructor(FrannHammer.Services.IMetadataService)

Create a new <a href="#characterscontroller">CharactersController</a> to interact with the server.

### DeleteCharacter(id)

Delete a <a href="#frannhammer.models.character">FrannHammer.Models.Character</a>.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |

#### Returns



### GetCharacter(id, fields)

Get a specific <a href="#frannhammer.models.dtos.characterdto">FrannHammer.Models.DTOs.CharacterDto</a>s metadata.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |
| fields | *System.String*<br>Specify which specific pieces of the response model you need via comma-separated values. 
E.g., id,name to get back just the id and name.
 |

#### Returns



### GetCharacterAttributesForCharacter(id, smashAttributeTypeId, fields)

Get all the <a href="#frannhammer.models.characterattribute">FrannHammer.Models.CharacterAttribute</a>s of a specific <a href="#frannhammer.models.character">FrannHammer.Models.Character</a>. These will be returned as <a href="#frannhammer.models.dtos.characterattributedto">FrannHammer.Models.DTOs.CharacterAttributeDto</a>s.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |
| smashAttributeTypeId | *System.Int32*<br> |
| fields | *System.String*<br>Specify which specific pieces of the response model you need via comma-separated values. 
E.g., id,name to get back just the id and name.
 |

#### Returns



### GetCharacterAttributesForCharacter(id, fields)

Get all the <a href="#frannhammer.models.characterattribute">FrannHammer.Models.CharacterAttribute</a>s of a specific <a href="#frannhammer.models.character">FrannHammer.Models.Character</a>. These will be returned as <a href="#frannhammer.models.dtos.characterattributedto">FrannHammer.Models.DTOs.CharacterAttributeDto</a>s.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |
| fields | *System.String*<br>Specify which specific pieces of the response model you need via comma-separated values. 
E.g., id,name to get back just the id and name.
 |

#### Returns



### GetCharacterAttributesForCharacterByName(name, smashAttributeTypeName, fields)

Get all the <a href="#frannhammer.models.characterattribute">FrannHammer.Models.CharacterAttribute</a>s of a specific <a href="#frannhammer.models.character">FrannHammer.Models.Character</a> by their name. These will be returned as <a href="#frannhammer.models.dtos.characterattributedto">FrannHammer.Models.DTOs.CharacterAttributeDto</a>s.

| Name | Description |
| ---- | ----------- |
| name | *System.String*<br> |
| smashAttributeTypeName | *System.String*<br> |
| fields | *System.String*<br>Specify which specific pieces of the response model you need via comma-separated values. 
E.g., id,name to get back just the id and name.
 |

#### Returns



### GetCharacterAttributesForCharacterByName(name, fields)

Get all the <a href="#frannhammer.models.characterattribute">FrannHammer.Models.CharacterAttribute</a>s of a specific <a href="#frannhammer.models.character">FrannHammer.Models.Character</a> by their name. These will be returned as <a href="#frannhammer.models.dtos.characterattributedto">FrannHammer.Models.DTOs.CharacterAttributeDto</a>s.

| Name | Description |
| ---- | ----------- |
| name | *System.String*<br> |
| fields | *System.String*<br>Specify which specific pieces of the response model you need via comma-separated values. 
E.g., id,name to get back just the id and name.
 |

#### Returns



### GetCharacterByName(name, fields)

Get a specific <a href="#frannhammer.models.dtos.characterdto">FrannHammer.Models.DTOs.CharacterDto</a>s details by their name.

| Name | Description |
| ---- | ----------- |
| name | *System.String*<br> |
| fields | *System.String*<br>Specify which specific pieces of the response model you need via comma-separated values. 
E.g., id,name to get back just the id and name.
 |

#### Returns



### GetCharacterDetailsById(id, fields)

Returns character metadata (<a href="#frannhammer.models.dtos.characterdto">FrannHammer.Models.DTOs.CharacterDto</a>), movement data (<a href="#frannhammer.models.dtos.movementdto">FrannHammer.Models.DTOs.MovementDto</a>) and character attribute data (<a href="#frannhammer.models.dtos.characterattributedto">FrannHammer.Models.DTOs.CharacterAttributeDto</a>) all in one request.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |
| fields | *System.String*<br> |

#### Returns



### GetCharacterDetailsByName(name, fields)

Returns character metadata (<a href="#frannhammer.models.dtos.characterdto">FrannHammer.Models.DTOs.CharacterDto</a>), movement data (<a href="#frannhammer.models.dtos.movementdto">FrannHammer.Models.DTOs.MovementDto</a>) and character attribute data (<a href="#frannhammer.models.dtos.characterattributedto">FrannHammer.Models.DTOs.CharacterAttributeDto</a>) all in one request.

| Name | Description |
| ---- | ----------- |
| name | *System.String*<br> |
| fields | *System.String*<br> |

#### Returns



### GetCharacterMoveAngles(id, fields)

Get all the <a href="#frannhammer.models.angle">FrannHammer.Models.Angle</a>s of a specific <a href="#frannhammer.models.character">FrannHammer.Models.Character</a>'s moves.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |
| fields | *System.String*<br>Specify which specific pieces of the response model you need via comma-separated values. 
E.g., id,name to get back just the id and name.
 |

#### Returns



### GetCharacterMoveAnglesByName(name, fields)

Get all the <a href="#frannhammer.models.angle">FrannHammer.Models.Angle</a>s of a specific <a href="#frannhammer.models.character">FrannHammer.Models.Character</a>'s moves by their name.

| Name | Description |
| ---- | ----------- |
| name | *System.String*<br> |
| fields | *System.String*<br>Specify which specific pieces of the response model you need via comma-separated values. 
E.g., id,name to get back just the id and name.
 |

#### Returns



### GetCharacterMoveBaseDamages(id, fields)

Get all the <a href="#frannhammer.models.basedamage">FrannHammer.Models.BaseDamage</a>s of a specific <a href="#frannhammer.models.character">FrannHammer.Models.Character</a>'s moves.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |
| fields | *System.String*<br>Specify which specific pieces of the response model you need via comma-separated values. 
/// E.g., id,name to get back just the id and name.
 |

#### Returns



### GetCharacterMoveBaseDamagesByName(name, fields)

Get all the <a href="#frannhammer.models.basedamage">FrannHammer.Models.BaseDamage</a>s of a specific <a href="#frannhammer.models.character">FrannHammer.Models.Character</a>'s moves by their name.

| Name | Description |
| ---- | ----------- |
| name | *System.String*<br> |
| fields | *System.String*<br>Specify which specific pieces of the response model you need via comma-separated values. 
/// E.g., id,name to get back just the id and name.
 |

#### Returns



### GetCharacterMoveHitboxes(id, fields)

Get all the <a href="#frannhammer.models.hitbox">FrannHammer.Models.Hitbox</a>es of a specific <a href="#frannhammer.models.character">FrannHammer.Models.Character</a>'s moves.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |
| fields | *System.String*<br>Specify which specific pieces of the response model you need via comma-separated values. 
E.g., id,name to get back just the id and name.
 |

#### Returns



### GetCharacterMoveHitboxesByName(name, fields)

Get all the <a href="#frannhammer.models.hitbox">FrannHammer.Models.Hitbox</a>es of a specific <a href="#frannhammer.models.character">FrannHammer.Models.Character</a>'s moves by their name.

| Name | Description |
| ---- | ----------- |
| name | *System.String*<br> |
| fields | *System.String*<br>Specify which specific pieces of the response model you need via comma-separated values. 
E.g., id,name to get back just the id and name.
 |

#### Returns



### GetCharacterMoveKnockbackGrowths(id, fields)

Get all the <a href="#frannhammer.models.knockbackgrowth">FrannHammer.Models.KnockbackGrowth</a>es of a specific <a href="#frannhammer.models.character">FrannHammer.Models.Character</a>'s moves.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |
| fields | *System.String*<br>Specify which specific pieces of the response model you need via comma-separated values. 
E.g., id,name to get back just the id and name.
 |

#### Returns



### GetCharacterMoveKnockbackGrowthsByName(name, fields)

Get all the <a href="#frannhammer.models.knockbackgrowth">FrannHammer.Models.KnockbackGrowth</a>es of a specific <a href="#frannhammer.models.character">FrannHammer.Models.Character</a>'s moves by their name.

| Name | Description |
| ---- | ----------- |
| name | *System.String*<br> |
| fields | *System.String*<br>Specify which specific pieces of the response model you need via comma-separated values. 
E.g., id,name to get back just the id and name.
 |

#### Returns



### GetCharacters(fields)

Get all of the <a href="#frannhammer.models.dtos.characterdto">FrannHammer.Models.DTOs.CharacterDto</a> details.

| Name | Description |
| ---- | ----------- |
| fields | *System.String*<br>Specify which specific pieces of the response model you need via comma-separated values. 
E.g., id,name to get back just the id and name.
 |

#### Returns



### GetDetailedMovesForCharacter(id, fields)

Get all the <a href="#frannhammer.models.move">FrannHammer.Models.Move</a> data for a specific <a href="#frannhammer.models.character">FrannHammer.Models.Character</a> broken out into stronger typed response objects. This is designed to make sifting through the data easier.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |
| fields | *System.String*<br> |

#### Returns



### GetDetailedMovesForCharacterByName(name, fields)

Get all the <a href="#frannhammer.models.move">FrannHammer.Models.Move</a> data for a specific <a href="#frannhammer.models.character">FrannHammer.Models.Character</a> broken out into stronger typed response objects. This is designed to make sifting through the data easier.

| Name | Description |
| ---- | ----------- |
| name | *System.String*<br> |
| fields | *System.String*<br> |

#### Returns



### GetMovementsForCharacter(id, fields)

Get all the <a href="#frannhammer.models.movement">FrannHammer.Models.Movement</a> data for a specific <a href="#frannhammer.models.character">FrannHammer.Models.Character</a>

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |
| fields | *System.String*<br>Specify which specific pieces of the response model you need via comma-separated values. 
E.g., id,name to get back just the id and name.
 |

#### Returns



### GetMovementsForCharacterByName(name, fields)

Get all the <a href="#frannhammer.models.movement">FrannHammer.Models.Movement</a> data for a specific <a href="#frannhammer.models.character">FrannHammer.Models.Character</a> by their name.

| Name | Description |
| ---- | ----------- |
| name | *System.String*<br> |
| fields | *System.String*<br>Specify which specific pieces of the response model you need via comma-separated values. 
E.g., id,name to get back just the id and name.
 |

#### Returns



### GetMovesForCharacter(id, fields)

Get all the <a href="#frannhammer.models.move">FrannHammer.Models.Move</a> data for a specific <a href="#frannhammer.models.character">FrannHammer.Models.Character</a>.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |
| fields | *System.String*<br>Specify which specific pieces of the response model you need via comma-separated values. 
E.g., id,name to get back just the id and name.
 |

#### Returns



### GetMovesForCharacterByName(name, fields)

Get all the <a href="#frannhammer.models.move">FrannHammer.Models.Move</a> data for a specific <a href="#frannhammer.models.character">FrannHammer.Models.Character</a> by their name.

| Name | Description |
| ---- | ----------- |
| name | *System.String*<br> |
| fields | *System.String*<br>Specify which specific pieces of the response model you need via comma-separated values. 
E.g., id,name to get back just the id and name.
 |

#### Returns



### GetThrowsForCharacter(id, fields)

Get all the <a href="#frannhammer.models.throw">FrannHammer.Models.Throw</a>s for the specific <a href="#frannhammer.models.character">FrannHammer.Models.Character</a>.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |
| fields | *System.String*<br>Specify which specific pieces of the response model you need via comma-separated values. 
E.g., id,name to get back just the id and name.
 |

#### Returns



### GetThrowsForCharacterByName(name, fields)

Get all the <a href="#frannhammer.models.throw">FrannHammer.Models.Throw</a>s for the specific <a href="#frannhammer.models.character">FrannHammer.Models.Character</a> by their name.

| Name | Description |
| ---- | ----------- |
| name | *System.String*<br> |
| fields | *System.String*<br>Specify which specific pieces of the response model you need via comma-separated values. 
E.g., id,name to get back just the id and name.
 |

#### Returns



### PostCharacter(dto)

Create a new <a href="#frannhammer.models.dtos.characterdto">FrannHammer.Models.DTOs.CharacterDto</a>.

| Name | Description |
| ---- | ----------- |
| dto | *FrannHammer.Models.DTOs.CharacterDto*<br> |

#### Returns



### PutCharacter(id, dto)

Update a <a href="#frannhammer.models.dtos.characterdto">FrannHammer.Models.DTOs.CharacterDto</a>.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |
| dto | *FrannHammer.Models.DTOs.CharacterDto*<br> |

#### Returns




## FirstActionableFramesController

Handles operation dealing with <a href="#frannhammer.models.firstactionableframe">FrannHammer.Models.FirstActionableFrame</a>

### Constructor(metadataService)

Create a new <a href="#firstactionableframescontroller">FirstActionableFramesController</a> to interact with the server.

| Name | Description |
| ---- | ----------- |
| metadataService | *FrannHammer.Services.IMetadataService*<br> |

### DeleteFirstActionableFrame(id)

Delete a <a href="#frannhammer.models.firstactionableframe">FrannHammer.Models.FirstActionableFrame</a>.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |

#### Returns



### GetFirstActionableFrame(id, fields)

Get a specific <a href="#frannhammer.models.dtos.firstactionableframedto">FrannHammer.Models.DTOs.FirstActionableFrameDto</a>s details.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |
| fields | *System.String*<br>Specify which specific pieces of the response model you need via comma-separated values. 
E.g., id,name to get back just the id and name.
 |

#### Returns



### GetFirstActionableFrames(fields)

Get all <a href="#frannhammer.models.dtos.firstactionableframedto">FrannHammer.Models.DTOs.FirstActionableFrameDto</a>s.

| Name | Description |
| ---- | ----------- |
| fields | *System.String*<br>Specify which specific pieces of the response model you need via comma-separated values. 
E.g., id,name to get back just the id and name.
 |

#### Returns



### PostFirstActionableFrame(dto)

Create a new <a href="#frannhammer.models.dtos.firstactionableframedto">FrannHammer.Models.DTOs.FirstActionableFrameDto</a>.

| Name | Description |
| ---- | ----------- |
| dto | *FrannHammer.Models.DTOs.FirstActionableFrameDto*<br> |

#### Returns



### PutFirstActionableFrame(id, dto)

Update a <a href="#frannhammer.models.dtos.firstactionableframedto">FrannHammer.Models.DTOs.FirstActionableFrameDto</a>.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |
| dto | *FrannHammer.Models.DTOs.FirstActionableFrameDto*<br> |

#### Returns




## HitboxesController

Handles operations dealing with <a href="#frannhammer.models.hitbox">FrannHammer.Models.Hitbox</a>s.

### Constructor(FrannHammer.Services.IMetadataService)

Create a new <a href="#hitboxescontroller">HitboxesController</a> to interact with the server.

### DeleteHitbox(id)

Delete a <a href="#frannhammer.models.hitbox">FrannHammer.Models.Hitbox</a>.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |

#### Returns



### GetHitbox(id, fields)

Get a specific <a href="#frannhammer.models.dtos.hitboxdto">FrannHammer.Models.DTOs.HitboxDto</a>s details.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |
| fields | *System.String*<br>Specify which specific pieces of the response model you need via comma-separated values. 
E.g., id,name to get back just the id and name.
 |

#### Returns



### GetHitboxes(fields)

Get all <a href="#frannhammer.models.dtos.hitboxdto">FrannHammer.Models.DTOs.HitboxDto</a>s.

| Name | Description |
| ---- | ----------- |
| fields | *System.String*<br>Specify which specific pieces of the response model you need via comma-separated values. 
E.g., id,name to get back just the id and name.
 |

#### Returns



### PostHitbox(dto)

Create a new <a href="#frannhammer.models.hitbox">FrannHammer.Models.Hitbox</a>.

| Name | Description |
| ---- | ----------- |
| dto | *FrannHammer.Models.DTOs.HitboxDto*<br> |

#### Returns



### PutHitbox(id, dto)

Update a <a href="#frannhammer.models.hitbox">FrannHammer.Models.Hitbox</a>.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |
| dto | *FrannHammer.Models.DTOs.HitboxDto*<br> |

#### Returns




## KnockbackGrowthsController

Handles operations dealing with <a href="#frannhammer.models.knockbackgrowth">FrannHammer.Models.KnockbackGrowth</a>s.

### Constructor(FrannHammer.Services.IMetadataService)

Create a new <a href="#knockbackgrowthscontroller">KnockbackGrowthsController</a> to interact with the server.

### DeleteKnockbackGrowth(id)

Delete a <a href="#frannhammer.models.knockbackgrowth">FrannHammer.Models.KnockbackGrowth</a>.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |

#### Returns



### GetKnockbackGrowth(id, fields)

Get a specific <a href="#frannhammer.models.dtos.knockbackgrowthdto">FrannHammer.Models.DTOs.KnockbackGrowthDto</a>s details.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |
| fields | *System.String*<br>Specify which specific pieces of the response model you need via comma-separated values. 
E.g., id,name to get back just the id and name.
 |

#### Returns



### GetKnockbackGrowths(fields)

Get all <a href="#frannhammer.models.dtos.knockbackgrowthdto">FrannHammer.Models.DTOs.KnockbackGrowthDto</a>s.

| Name | Description |
| ---- | ----------- |
| fields | *System.String*<br>Specify which specific pieces of the response model you need via comma-separated values. 
E.g., id,name to get back just the id and name.
 |

#### Returns



### PostKnockbackGrowth(dto)

Create a new <a href="#frannhammer.models.dtos.knockbackgrowthdto">FrannHammer.Models.DTOs.KnockbackGrowthDto</a>.

| Name | Description |
| ---- | ----------- |
| dto | *FrannHammer.Models.DTOs.KnockbackGrowthDto*<br> |

#### Returns



### PutKnockbackGrowth(id, dto)

Update a <a href="#frannhammer.models.dtos.knockbackgrowthdto">FrannHammer.Models.DTOs.KnockbackGrowthDto</a>.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |
| dto | *FrannHammer.Models.DTOs.KnockbackGrowthDto*<br> |

#### Returns




## MovementsController

Handles server operations dealing with <a href="#frannhammer.models.movement">FrannHammer.Models.Movement</a>s.

### Constructor(FrannHammer.Services.IMetadataService)

Create a new <a href="#movementscontroller">MovementsController</a>.

### DeleteMovement(id)

Delete a <a href="#frannhammer.models.movement">FrannHammer.Models.Movement</a>.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |

#### Returns



### GetMovement(id, fields)

Get a specific <a href="#frannhammer.models.movement">FrannHammer.Models.Movement</a>.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |
| fields | *System.String*<br>Specify which specific pieces of the response model you need via comma-separated values. 
E.g., id,name to get back just the id and name.
 |

#### Returns



### GetMovements(fields)

Get all movement data.

| Name | Description |
| ---- | ----------- |
| fields | *System.String*<br>Specify which specific pieces of the response model you need via comma-separated values. 
E.g., id,name to get back just the id and name.
 |

### GetMovementsByName(name, fields)

Get all of the <a href="#frannhammer.models.movement">FrannHammer.Models.Movement</a> data that is a specific name.

| Name | Description |
| ---- | ----------- |
| name | *System.String*<br> |
| fields | *System.String*<br>Specify which specific pieces of the response model you need via comma-separated values. 
E.g., id,name to get back just the id and name.
 |

#### Returns



### PostMovement(dto)

Create a new <a href="#frannhammer.models.movement">FrannHammer.Models.Movement</a>.

| Name | Description |
| ---- | ----------- |
| dto | *FrannHammer.Models.DTOs.MovementDto*<br> |

#### Returns



### PutMovement(id, dto)

Update a specific <a href="#frannhammer.models.movement">FrannHammer.Models.Movement</a>.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |
| dto | *FrannHammer.Models.DTOs.MovementDto*<br> |

#### Returns




## MovesController

Handles server operations dealing with <a href="#frannhammer.models.move">FrannHammer.Models.Move</a>s.

### Constructor(FrannHammer.Services.IMetadataService,StackExchange.Redis.IConnectionMultiplexer)

Create a new <a href="#movescontroller">MovesController</a>.

### DeleteMove(id)

Delete a <a href="#frannhammer.models.move">FrannHammer.Models.Move</a>.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |

#### Returns



### GetMove(id, fields)

Get a specific <a href="#frannhammer.models.move">FrannHammer.Models.Move</a>.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |
| fields | *System.String*<br>Specify which specific pieces of the response model you need via comma-separated values. 
E.g., id,name to get back just the id and name.
 |

#### Returns



### GetMoveAngleData(id, fields)

Get the <a href="#frannhammer.models.angle">FrannHammer.Models.Angle</a> data associated with this move.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |
| fields | *System.String*<br>Specify which specific pieces of the response model you need via comma-separated values. 
E.g., id,name to get back just the id and name.
 |

#### Returns



### GetMoveAngleDataByName(name, fields)

Get the <a href="#frannhammer.models.angle">FrannHammer.Models.Angle</a> data associated with this move by their name.

| Name | Description |
| ---- | ----------- |
| name | *System.String*<br> |
| fields | *System.String*<br>Specify which specific pieces of the response model you need via comma-separated values. 
E.g., id,name to get back just the id and name.
 |

#### Returns



### GetMoveAutocancelData(id, fields)

Get the <a href="#frannhammer.models.autocancel">FrannHammer.Models.Autocancel</a> data associated with this move.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |
| fields | *System.String*<br>Specify which specific pieces of the response model you need via comma-separated values. 
E.g., id,name to get back just the id and name.
 |

#### Returns



### GetMoveAutocancelDataByName(name, fields)

Get the <a href="#frannhammer.models.autocancel">FrannHammer.Models.Autocancel</a> data associated with this move by their name.

| Name | Description |
| ---- | ----------- |
| name | *System.String*<br> |
| fields | *System.String*<br>Specify which specific pieces of the response model you need via comma-separated values. 
E.g., id,name to get back just the id and name.
 |

#### Returns



### GetMoveBaseDamageData(id, fields)

Get the <a href="#frannhammer.models.basedamage">FrannHammer.Models.BaseDamage</a> data associated with this move.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |
| fields | *System.String*<br>Specify which specific pieces of the response model you need via comma-separated values. 
E.g., id,name to get back just the id and name.
 |

#### Returns



### GetMoveBaseDamageDataByName(name, fields)

Get the <a href="#frannhammer.models.basedamage">FrannHammer.Models.BaseDamage</a> data associated with this move by their name.

| Name | Description |
| ---- | ----------- |
| name | *System.String*<br> |
| fields | *System.String*<br>Specify which specific pieces of the response model you need via comma-separated values. 
E.g., id,name to get back just the id and name.
 |

#### Returns



### GetMoveBaseKnockbackData(id, fields)

Get the <a href="#frannhammer.models.baseknockback">FrannHammer.Models.BaseKnockback</a> data associated with this move.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |
| fields | *System.String*<br>Specify which specific pieces of the response model you need via comma-separated values. 
E.g., id,name to get back just the id and name.
 |

#### Returns



### GetMoveBaseKnockbackData(name, fields)

Get the <a href="#frannhammer.models.baseknockback">FrannHammer.Models.BaseKnockback</a> data associated with this move by their name.

| Name | Description |
| ---- | ----------- |
| name | *System.String*<br> |
| fields | *System.String*<br>Specify which specific pieces of the response model you need via comma-separated values. 
E.g., id,name to get back just the id and name.
 |

#### Returns



### GetMoveFirstActionableFrameData(id, fields)

Get the <a href="#frannhammer.models.firstactionableframe">FrannHammer.Models.FirstActionableFrame</a> data associated with this <a href="#frannhammer.models.move">FrannHammer.Models.Move</a>.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |
| fields | *System.String*<br> |

#### Returns



### GetMoveFirstActionableFrameDataByName(name, fields)

Get the <a href="#frannhammer.models.firstactionableframe">FrannHammer.Models.FirstActionableFrame</a> data associated with this <a href="#frannhammer.models.move">FrannHammer.Models.Move</a> by their name.

| Name | Description |
| ---- | ----------- |
| name | *System.String*<br> |
| fields | *System.String*<br> |

#### Returns



### GetMoveHitboxData(id, fields)

Get the <a href="#frannhammer.models.hitbox">FrannHammer.Models.Hitbox</a> data associated with this move.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |
| fields | *System.String*<br>Specify which specific pieces of the response model you need via comma-separated values. 
E.g., id,name to get back just the id and name.
 |

#### Returns



### GetMoveHitboxDataByName(name, fields)

Get the <a href="#frannhammer.models.hitbox">FrannHammer.Models.Hitbox</a> data associated with this move by their name.

| Name | Description |
| ---- | ----------- |
| name | *System.String*<br> |
| fields | *System.String*<br>Specify which specific pieces of the response model you need via comma-separated values. 
E.g., id,name to get back just the id and name.
 |

#### Returns



### GetMoveKnockbackGrowthData(id, fields)

Get the <a href="#frannhammer.models.knockbackgrowth">FrannHammer.Models.KnockbackGrowth</a> data associated with this <a href="#frannhammer.models.move">FrannHammer.Models.Move</a>.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |
| fields | *System.String*<br>Specify which specific pieces of the response model you need via comma-separated values. 
E.g., id,name to get back just the id and name.
 |

#### Returns



### GetMoveKnockbackGrowthDataByName(name, fields)

Get the <a href="#frannhammer.models.knockbackgrowth">FrannHammer.Models.KnockbackGrowth</a> data associated with this <a href="#frannhammer.models.move">FrannHammer.Models.Move</a> by their name.

| Name | Description |
| ---- | ----------- |
| name | *System.String*<br> |
| fields | *System.String*<br>Specify which specific pieces of the response model you need via comma-separated values. 
E.g., id,name to get back just the id and name.
 |

#### Returns



### GetMoveLandingLagData(id, fields)

Get the <a href="#frannhammer.models.landinglag">FrannHammer.Models.LandingLag</a> data associated with this move.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |
| fields | *System.String*<br>Specify which specific pieces of the response model you need via comma-separated values. 
E.g., id,name to get back just the id and name.
 |

#### Returns



### GetMoveLandingLagDataByName(name, fields)

Get the <a href="#frannhammer.models.landinglag">FrannHammer.Models.LandingLag</a> data associated with this move by their name.

| Name | Description |
| ---- | ----------- |
| name | *System.String*<br> |
| fields | *System.String*<br>Specify which specific pieces of the response model you need via comma-separated values. 
E.g., id,name to get back just the id and name.
 |

#### Returns



### GetMoves(fields)

Get all moves.

| Name | Description |
| ---- | ----------- |
| fields | *System.String*<br>Specify which specific pieces of the response model you need via comma-separated values. 
E.g., id,name to get back just the id and name.
 |

#### Returns



### GetMovesByName(name, fields)

Get all moves that have a specific name.

| Name | Description |
| ---- | ----------- |
| name | *System.String*<br> |
| fields | *System.String*<br>Specify which specific pieces of the response model you need via comma-separated values. 
E.g., id,name to get back just the id and name.
 |

#### Returns



### GetMoveSetKnockbackData(id, fields)

Get the <a href="#frannhammer.models.setknockback">FrannHammer.Models.SetKnockback</a> data associated with this move.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |
| fields | *System.String*<br>Specify which specific pieces of the response model you need via comma-separated values. 
E.g., id,name to get back just the id and name.
 |

#### Returns



### GetMoveSetKnockbackDataByName(name, fields)

Get the <a href="#frannhammer.models.setknockback">FrannHammer.Models.SetKnockback</a> data associated with this move by their name.

| Name | Description |
| ---- | ----------- |
| name | *System.String*<br> |
| fields | *System.String*<br>Specify which specific pieces of the response model you need via comma-separated values. 
E.g., id,name to get back just the id and name.
 |

#### Returns



### MovesThatMeetCriteria(moveSearchModel, fields)

Search through <a href="#frannhammer.models.move">FrannHammer.Models.Move</a>s based on their individual attributes.

| Name | Description |
| ---- | ----------- |
| moveSearchModel | *FrannHammer.Models.MoveSearchModel*<br> |
| fields | *System.String*<br> |

#### Returns



### PostMove(dto)

Create a new <a href="#frannhammer.models.move">FrannHammer.Models.Move</a>.

| Name | Description |
| ---- | ----------- |
| dto | *FrannHammer.Models.DTOs.MoveDto*<br> |

#### Returns



### PutMove(id, dto)

Update a <a href="#frannhammer.models.move">FrannHammer.Models.Move</a>.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |
| dto | *FrannHammer.Models.DTOs.MoveDto*<br> |

#### Returns




## NotationsController

Handles operations dealing with <a href="#frannhammer.models.notation">FrannHammer.Models.Notation</a>s.

### Constructor(metadataService)

Create a new <a href="#notationscontroller">NotationsController</a> to interact with the server.

| Name | Description |
| ---- | ----------- |
| metadataService | *FrannHammer.Services.IMetadataService*<br> |

### DeleteNotation(id)

Delete a <a href="#frannhammer.models.notation">FrannHammer.Models.Notation</a>.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |

#### Returns



### GetNotation(id, fields)

Get a specific <a href="#frannhammer.models.notation">FrannHammer.Models.Notation</a>s details.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |
| fields | *System.String*<br>Specify which specific pieces of the response model you need via comma-separated values. 
E.g., id,name to get back just the id and name.
 |

#### Returns



### GetNotations(fields)

Get all <a href="#frannhammer.models.notation">FrannHammer.Models.Notation</a>s.

| Name | Description |
| ---- | ----------- |
| fields | *System.String*<br>Specify which specific pieces of the response model you need via comma-separated values. 
E.g., id,name to get back just the id and name.
 |

#### Returns



### PostNotation(dto)

Create a new <a href="#frannhammer.models.notation">FrannHammer.Models.Notation</a>.

| Name | Description |
| ---- | ----------- |
| dto | *FrannHammer.Models.DTOs.NotationDto*<br> |

#### Returns



### PutNotation(id, dto)

Update a <a href="#frannhammer.models.notation">FrannHammer.Models.Notation</a>.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |
| dto | *FrannHammer.Models.DTOs.NotationDto*<br> |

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




## SetKnockbacksController

Handles operations dealing with <a href="#frannhammer.models.setknockback">FrannHammer.Models.SetKnockback</a>s.

### Constructor(metadataService)

Create a new <a href="#setknockbackscontroller">SetKnockbacksController</a> to interact with the server.

| Name | Description |
| ---- | ----------- |
| metadataService | *FrannHammer.Services.IMetadataService*<br> |

### DeleteSetKnockback(id)

Delete a <a href="#frannhammer.models.setknockback">FrannHammer.Models.SetKnockback</a>.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |

#### Returns



### GetSetKnockback(id, fields)

Get a specific <a href="#frannhammer.models.dtos.setknockbackdto">FrannHammer.Models.DTOs.SetKnockbackDto</a>s details.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |
| fields | *System.String*<br>Specify which specific pieces of the response model you need via comma-separated values. 
E.g., id,name to get back just the id and name.
 |

#### Returns



### GetSetKnockbacks(fields)

Get all <a href="#frannhammer.models.dtos.setknockbackdto">FrannHammer.Models.DTOs.SetKnockbackDto</a>s.

| Name | Description |
| ---- | ----------- |
| fields | *System.String*<br>Specify which specific pieces of the response model you need via comma-separated values. 
E.g., id,name to get back just the id and name.
 |

#### Returns



### PostSetKnockback(dto)

Create a new <a href="#frannhammer.models.dtos.setknockbackdto">FrannHammer.Models.DTOs.SetKnockbackDto</a>.

| Name | Description |
| ---- | ----------- |
| dto | *FrannHammer.Models.DTOs.SetKnockbackDto*<br> |

#### Returns



### PutSetKnockback(id, dto)

Update a <a href="#frannhammer.models.dtos.setknockbackdto">FrannHammer.Models.DTOs.SetKnockbackDto</a>.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |
| dto | *FrannHammer.Models.DTOs.SetKnockbackDto*<br> |

#### Returns




## SmashAttributeTypesController

Handles the more broad types that can be assigned to other metadata in the Db.

### Constructor(FrannHammer.Services.ISmashAttributeTypeService)

Create a new <a href="#smashattributetypescontroller">SmashAttributeTypesController</a> to interact with the server.

### DeleteSmashAttributeType(id)

Delete an existing <a href="#frannhammer.models.smashattributetype">FrannHammer.Models.SmashAttributeType</a>.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |

#### Returns



### GetAllCharacterAttributeOfSmashAttributeType(id, fields)

Get back all of the <a href="#frannhammer.models.smashattributetype">FrannHammer.Models.SmashAttributeType</a>s of a specific id as <a href="#frannhammer.models.characterattribute">FrannHammer.Models.CharacterAttribute</a> objects. This call parses the returned <a href="#frannhammer.models.characterattribute">FrannHammer.Models.CharacterAttribute</a>s into <a href="#frannhammer.models.dtos.characterattributerowdto">FrannHammer.Models.DTOs.CharacterAttributeRowDto</a>, similar to how they are displayed on KuroganeHammer.com.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |
| fields | *System.String*<br>Specify which specific pieces of the response model you need via comma-separated values. 
E.g., id,name to get back just the id and name.
 |

#### Returns



### GetAllCharacterAttributeOfSmashAttributeTypeByName(name, fields)

Get back all of the <a href="#frannhammer.models.smashattributetype">FrannHammer.Models.SmashAttributeType</a>s of a specific name. as <a href="#frannhammer.models.characterattribute">FrannHammer.Models.CharacterAttribute</a> objects. This call parses the returned <a href="#frannhammer.models.characterattribute">FrannHammer.Models.CharacterAttribute</a>s into <a href="#frannhammer.models.dtos.characterattributerowdto">FrannHammer.Models.DTOs.CharacterAttributeRowDto</a>, similar to how they are displayed on KuroganeHammer.com.

| Name | Description |
| ---- | ----------- |
| name | *System.String*<br> |
| fields | *System.String*<br>Specify which specific pieces of the response model you need via comma-separated values. 
E.g., id,name to get back just the id and name.
 |

#### Returns



### GetSmashAttributeType(id, fields)

Get a specific <a href="#frannhammer.models.smashattributetype">FrannHammer.Models.SmashAttributeType</a>.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |
| fields | *System.String*<br>Specify which specific pieces of the response model you need via comma-separated values. 
E.g., id,name to get back just the id and name.
 |

#### Returns



### GetSmashAttributeTypeByName(name, fields)

Get a specific <a href="#frannhammer.models.smashattributetype">FrannHammer.Models.SmashAttributeType</a> by name.

| Name | Description |
| ---- | ----------- |
| name | *System.String*<br> |
| fields | *System.String*<br>Specify which specific pieces of the response model you need via comma-separated values. 
E.g., id,name to get back just the id and name.
 |

#### Returns



### GetSmashAttributeTypes(fields)

Get all of the stored <a href="#frannhammer.models.smashattributetype">FrannHammer.Models.SmashAttributeType</a>s.

| Name | Description |
| ---- | ----------- |
| fields | *System.String*<br>Specify which specific pieces of the response model you need via comma-separated values. 
E.g., id,name to get back just the id and name.
 |

#### Returns



### PostSmashAttributeType(dto)

Create a new <a href="#frannhammer.models.smashattributetype">FrannHammer.Models.SmashAttributeType</a>.

| Name | Description |
| ---- | ----------- |
| dto | *FrannHammer.Models.DTOs.SmashAttributeTypeDto*<br> |

#### Returns



### PutSmashAttributeType(id, dto)

Update an existing <a href="#frannhammer.models.smashattributetype">FrannHammer.Models.SmashAttributeType</a>.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |
| dto | *FrannHammer.Models.DTOs.SmashAttributeTypeDto*<br> |

#### Returns




## ThrowsController

Handles operations dealing with <a href="#frannhammer.models.throw">FrannHammer.Models.Throw</a>s.

### Constructor(FrannHammer.Services.IMetadataService)

Create a new <a href="#throwscontroller">ThrowsController</a> to interact with the server.

### DeleteThrow(id)

Delete a <a href="#frannhammer.models.throw">FrannHammer.Models.Throw</a>.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |

#### Returns



### GetThrow(id, fields)

Get a specific <a href="#frannhammer.models.dtos.throwdto">FrannHammer.Models.DTOs.ThrowDto</a>s details.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |
| fields | *System.String*<br>Specify which specific pieces of the response model you need via comma-separated values. 
E.g., id,name to get back just the id and name.
 |

#### Returns



### GetThrows(fields)

Get all <a href="#frannhammer.models.dtos.throwdto">FrannHammer.Models.DTOs.ThrowDto</a>s.

| Name | Description |
| ---- | ----------- |
| fields | *System.String*<br>Specify which specific pieces of the response model you need via comma-separated values. 
E.g., id,name to get back just the id and name.
 |

#### Returns



### PostThrow(dto)

Create a new <a href="#frannhammer.models.dtos.throwdto">FrannHammer.Models.DTOs.ThrowDto</a>.

| Name | Description |
| ---- | ----------- |
| dto | *FrannHammer.Models.DTOs.ThrowDto*<br> |

#### Returns



### PutThrow(id, dto)

Update a <a href="#frannhammer.models.dtos.throwdto">FrannHammer.Models.DTOs.ThrowDto</a>.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |
| dto | *FrannHammer.Models.DTOs.ThrowDto*<br> |

#### Returns




## ThrowTypesController

Handles operations dealing with <a href="#frannhammer.models.throwtype">FrannHammer.Models.ThrowType</a>s.

### Constructor(FrannHammer.Services.IMetadataService)

Create a new <a href="#throwtypescontroller">ThrowTypesController</a> to interact with the server.

### DeleteThrowType(id)

Delete a <a href="#frannhammer.models.throwtype">FrannHammer.Models.ThrowType</a>.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |

#### Returns



### GetThrowType(id, fields)

Get a specific <a href="#frannhammer.models.throw">FrannHammer.Models.Throw</a>s details.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |
| fields | *System.String*<br>Specify which specific pieces of the response model you need via comma-separated values. 
E.g., id,name to get back just the id and name.
 |

#### Returns



### GetThrowTypes(fields)

Get all <a href="#frannhammer.models.throw">FrannHammer.Models.Throw</a>s.

| Name | Description |
| ---- | ----------- |
| fields | *System.String*<br>Specify which specific pieces of the response model you need via comma-separated values. 
E.g., id,name to get back just the id and name.
 |

#### Returns



### PostThrowType(dto)

Create a new <a href="#frannhammer.models.throwtype">FrannHammer.Models.ThrowType</a>.

| Name | Description |
| ---- | ----------- |
| dto | *FrannHammer.Models.DTOs.ThrowTypeDto*<br> |

#### Returns



### PutThrowType(id, dto)

Update a <a href="#frannhammer.models.throwtype">FrannHammer.Models.ThrowType</a>.

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br> |
| dto | *FrannHammer.Models.DTOs.ThrowTypeDto*<br> |

#### Returns




## AiHandleErrorAttribute

Middleware for pushing exceptional data to the Application Insights instance.


## ExcludedDataFilter

Filters out Application Insights data that I do not want to store right now.
