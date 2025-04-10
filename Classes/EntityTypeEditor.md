# Entity Type Editor

Used to allow DIS Entity Types to be shown in the Unity Inspector panel. Houses variables contained in a DIS Entity Type.

```c#
public class EntityTypeEditor
```

## Includes

* [OpenDis.Dis1998](https://github.com/open-dis/open-dis-csharp/tree/master/CsharpDis6/OpenDis/Dis1998)
* [System.Text](https://learn.microsoft.com/en-us/dotnet/api/system.text?view=net-8.0)

[Back to Top](#entity-type-editor)

---

## Members

|Access||Type|Name|Description|
|---|---|---:|---|---|
|Public||byte|[category](#category)|This field shall specify the main category that describes the entity. The enumerations of category depend upon both the Kind and Domain.|
|Public||ushort|[country](#country)|This field shall specify the country to which the design of the entity is attributed. This field shall be represented by a 16-bit enumeration.|
|Public|const|string|[DELIMITER_PERIOD](#delimiter_period)|Constant field that contains a the "." character.|
|Public||byte|[domain](#domain)|This field shall specify the domain in which the equipment operates except for munition entities. For Munition entities this field shall specify the domain of the target.|
|Public||byte|[entityKind](#entitykind)|This field shall identify the Kind of Entity.|
|Public||byte|[extra](#extra)|This field shall specify extra information required to describe a particular entity. The contents of this field shall depend on the type of entity represented.|
|Public||byte|[specific](#specific)|This field shall specify specific information about an entity based upon the subcategory field to which it belongs.|
|Public||byte|[subcategory](#subcategory)|This field shall specify a particular subcategory to which the entity belongs based on the category and the country.|
|Public||bool|[UseSpecific_Category](#usespecific_category)|If the category should be represented by a specific value or a wildcard. If field is true, a specific value is used. If field is false, a wildcard will be used.|
|Public||bool|[UseSpecific_Country](#usespecific_country)|If the country should be represented by a specific value or a wildcard. If field is true, a specific value is used. If field is false, a wildcard will be used.|
|Public||bool|[UseSpecific_Domain](#usespecific_domain)|If the domain should be represented by a specific value or a wildcard. If field is true, a specific value is used. If field is false, a wildcard will be used.|
|Public||bool|[UseSpecific_EntityKind](#usespecific_entitykind)|If the entity kind should be represented by a specific value or a wildcard. If field is true, a specific value is used. If field is false, a wildcard will be used.|
|Public||bool|[UseSpecific_Extra](#usespecific_extra)|If the extra should be represented by a specific value or a wildcard. If field is true, a specific value is used. If field is false, a wildcard will be used.|
|Public||bool|[UseSpecific_Specific](#usespecific_specific)|If the specific should be represented by a specific value or a wildcard. If field is true, a specific value is used. If field is false, a wildcard will be used.|
|Public||bool|[UseSpecific_Subcategory](#usespecific_subcategory)|If the subcategory should be represented by a specific value or a wildcard. If field is true, a specific value is used. If field is false, a wildcard will be used.|

[Back to Top](#entity-type-editor)

---

## Constructors

|Name|Description|
|---|---|
|[EntityTypeEditor](#entitytypeeditor)()|Default constructor|
|[EntityTypeEditor](#entitytypeeditor-1)([EntityType](https://github.com/open-dis/open-dis-csharp/blob/master/CsharpDis6/OpenDis/Dis1998/Generated/EntityType.cs) EntityTypeIn)|Constructor that takes in the OpenDIS EntityType struct|

## Functions

|Access||Return|Name|Description|
|---|---|---:|---|---|
|Public||[EntityTypeEditor](#entity-type-editor)|[DeepCopyEntityType](#deepcopyentitytype)()|Creates a copy of this [EntityTypeEditor](#entity-type-editor).|
|Public||void|[fromEntityType](#fromentitytype)([EntityType](https://github.com/open-dis/open-dis-csharp/blob/master/CsharpDis6/OpenDis/Dis1998/Generated/EntityType.cs) EntityTypeIn)|Converts the DIS Entity Type to an [EntityTypeEditor](#entity-type-editor).|
|Public||bool|[EntityTypeFieldEqualTo](#entitytypefieldequalto)(ushort lhs, ushort rhs, bool lhsUseSpecific, bool rhsUseSpecific)|Utilized for determining if an entity type field is equivalent to another. Takes wildcards into account.|
|Public||bool|[EntityTypeFieldGreaterThan](#entitytypefieldgreaterthan)(ushort lhs, ushort rhs, bool lhsUseSpecific, bool rhsUseSpecific)|Utilized for determining if an entity type field is greater than another. Takes wildcards into account.|
|Public||bool|[EntityTypeFieldLessThan](#entitytypefieldlessthan)(ushort lhs, ushort rhs, bool lhsUseSpecific, bool rhsUseSpecific)|Utilized for determining if an entity type field is less than another. Takes wildcards into account.|
|Public||[EntityTypeEditor](#entity-type-editor)|[FillWildcards](#fillwildcards)([EntityTypeEditor](#entity-type-editor) WildcardFiller)|Utilized for wildcard Entity Types. Replaces wildcard placeholders with actual values.|
|Public|override|int|[GetHashCode](#gethashcode)()|Converts an [EntityTypeEditor](#entity-type-editor) to be usable as a hash.|
|Public||bool|[HasWildcards](#haswildcards)()|Utilized for determining if an entity type has any wildcard values in it.|
|Public||bool|[Equals](#equals)([EntityTypeEditor](#entity-type-editor) Other)|Checks if the given [EntityTypeEditor](#entity-type-editor) is equal to this.|
|Public||bool|[LessThan](#lessthan)([EntityTypeEditor](#entity-type-editor) Other)|Checks if the given [EntityTypeEditor](#entity-type-editor) is less than this.|
|Public||[EntityType](https://github.com/open-dis/open-dis-csharp/blob/master/CsharpDis6/OpenDis/Dis1998/Generated/EntityType.cs)|[toEntityType](#toentitytype)()|Converts the [EntityTypeEditor](#entity-type-editor) to a DIS Entity Type.|
|Public|override|string|[ToString](#tostring)()|Converts the [EntityTypeEditor](#entity-type-editor) to a string.|

## Operator Overloads

|Return|Name|Description|
|---:|---|---|
|bool|[operator==](#operator)(const [EntityTypeEditor](#entity-type-editor) Other)|Overloads the == operator. Compares two Entity Types to see if they are equal.|
|bool|[operator!=](#operator-1)(const [EntityTypeEditor](#entity-type-editor) Other)|Overloads the != operator. Compares two Entity Types to see if they are not equal.|
|bool|[operator<](#operator-2)(const [EntityTypeEditor](#entity-type-editor) Other)|Overloads the < operator. Compares two Entity Types to see if this Entity Type is less than the passed Entity Type.|
|bool|[operator>](#operator-3)(const [EntityTypeEditor](#entity-type-editor) Other)|Overloads the > operator. Compares two Entity Types to see if this Entity Type is greater than the passed Entity Type.|
|bool|[operator<=](#operator-4)(const [EntityTypeEditor](#entity-type-editor) Other)|Overloads the <= operator. Compares two Entity Types to see if this Entity Type is less than or equal to the passed Entity Type.|
|bool|[operator>=](#operator-5)(const [EntityTypeEditor](#entity-type-editor) Other)|Overloads the >= operator. Compares two Entity Types to see if this Entity Type is greater than or equal to the passed Entity Type.|

[Back to Top](#entity-type-editor)

---

## Details

### Category

```c#
byte Category
```

This field shall specify the main category that describes the entity. The enumerations of category depend upon both the Kind and Domain.

[Back to Top](#entity-type-editor)

---

### Country

```c#
ushort Country
```

This field shall specify the country to which the design of the entity is attributed. This field shall be represented by a 16-bit enumeration.

[Back to Top](#entity-type-editor)

---

### DELIMITER_PERIOD

```c#
public const string DELIMITER_PERIOD = "."
```

Constant field that contains a the "." character.

[Back to Top](#entity-type-editor)

---

### Domain

```c#
byte Domain
```

This field shall specify the domain in which the equipment operates except for munition entities. For Munition entities this field shall specify the domain of the target.

[Back to Top](#entity-type-editor)

---

### EntityKind

```c#
byte EntityKind
```

This field shall identify the Kind of Entity.

[Back to Top](#entity-type-editor)

---

### Extra

```c#
byte Extra
```

This field shall specify extra information required to describe a particular entity. The contents of this field shall depend on the type of entity represented.

[Back to Top](#entity-type-editor)

---

### Specific

```c#
byte Specific
```

This field shall specify specific information about an entity based upon the subcategory field to which it belongs.

[Back to Top](#entity-type-editor)

---

### Subcategory

```c#
byte Subcategory
```

This field shall specify a particular subcategory to which the entity belongs based on the category and the country.

[Back to Top](#entity-type-editor)

---

### UseSpecific_Category

```c#
bool UseSpecific_Category
```

If the category should be represented by a specific value or a wildcard. If field is true, a specific value is used. If field is false, a wildcard will be used.

[Back to Top](#entity-type-editor)

---

### UseSpecific_Country

```c#
bool UseSpecific_Country
```

If the country should be represented by a specific value or a wildcard. If field is true, a specific value is used. If field is false, a wildcard will be used.

[Back to Top](#entity-type-editor)

---

### UseSpecific_Domain

```c#
bool UseSpecific_Domain
```

If the domain should be represented by a specific value or a wildcard. If field is true, a specific value is used. If field is false, a wildcard will be used.

[Back to Top](#entity-type-editor)

---

### UseSpecific_EntityKind

```c#
bool UseSpecific_EntityKind
```

If the entity kind should be represented by a specific value or a wildcard. If field is true, a specific value is used. If field is false, a wildcard will be used.

[Back to Top](#entity-type-editor)

---

### UseSpecific_Extra

```c#
bool UseSpecific_Extra
```

If the extra should be represented by a specific value or a wildcard. If field is true, a specific value is used. If field is false, a wildcard will be used.

[Back to Top](#entity-type-editor)

---

### UseSpecific_Specific

```c#
bool UseSpecific_Specific
```

If the specific should be represented by a specific value or a wildcard. If field is true, a specific value is used. If field is false, a wildcard will be used.

[Back to Top](#entity-type-editor)

---

### UseSpecific_Subcategory

```c#
bool UseSpecific_Subcategory
```

If the subcategory should be represented by a specific value or a wildcard. If field is true, a specific value is used. If field is false, a wildcard will be used.

[Back to Top](#entity-type-editor)

---

### EntityTypeEditor

```c#
EntityTypeEditor()
```

Default constructor

[Back to Top](#entity-type-editor)

---

### EntityTypeEditor

```c#
EntityTypeEditor(
    EntityType EntityTypeIn
)
```

Constructor that takes in the OpenDIS EntityType struct.

|Parameter|Description|
|---|---|
|EntityType|The OpenDIS EntityType struct to convert to an [EntityType](https://github.com/open-dis/open-dis-csharp/blob/master/CsharpDis6/OpenDis/Dis1998/Generated/EntityType.cs) struct.|

[Back to Top](#entity-type-editor)

---

### DeepCopyEntityType

```c#
public EntityTypeEditor DeepCopyEntityType()
```

Creates a copy of this [EntityTypeEditor](#entity-type-editor).

|Returns|
|---|
|The copy of this [EntityTypeEditor](#entity-type-editor).|

[Back to Top](#entity-type-editor)

---

### FromEntityType

```c#
public void fromEntityType
(
    EntityType EntityTypeIn
)
```

Converts the DIS Entity Type to an [EntityTypeEditor](#entity-type-editor).

|Parameter|Description|
|---|---|
|EntityTypeIn|The DIS Entity Type to convert.|

[Back to Top](#entity-type-editor)

---

### EntityTypeFieldEqualTo

```c#
bool EntityTypeFieldEqualTo(
    ushort lhs,
    ushort rhs,
    bool lhsUseSpecific,
    bool rhsUseSpecific
)
```

Utilized for determining if an entity type field is equivalent to another. Takes wildcards into account.

|Parameter|Description|
|---|---|
|lhs|The entity type field to act as the left hand side in the comparison.|
|rhs|The entity type field to act as the right hand side in the comparison.|
|lhsUseSpecific|Whether the left hand side field is acting as a specific value or a wildcard.|
|rhsUseSpecific|Whether the right hand side field is acting as a specific value or a wildcard.|

|Returns|
|---|
|A boolean specifying whether or not the lhs is equal to the rhs.|

[Back to Top](#entity-type-editor)

---

### EntityTypeFieldGreaterThan

```c#
bool EntityTypeFieldGreaterThan(
    ushort lhs,
    ushort rhs,
    bool lhsUseSpecific,
    bool rhsUseSpecific
)
```

Utilized for determining if an entity type field is greater than another. Takes wildcards into account.

|Parameter|Description|
|---|---|
|lhs|The entity type field to act as the left hand side in the comparison.|
|rhs|The entity type field to act as the right hand side in the comparison.|
|lhsUseSpecific|Whether the left hand side field is acting as a specific value or a wildcard.|
|rhsUseSpecific|Whether the right hand side field is acting as a specific value or a wildcard.|

|Returns|
|---|
|A boolean specifying whether or not the lhs is greater than the rhs.|

[Back to Top](#entity-type-editor)

---

### EntityTypeFieldLessThan

```c#
bool EntityTypeFieldLessThan(
    ushort lhs,
    ushort rhs,
    bool lhsUseSpecific,
    bool rhsUseSpecific
)
```

Utilized for determining if an entity type field is less than another. Takes wildcards into account.

|Parameter|Description|
|---|---|
|lhs|The entity type field to act as the left hand side in the comparison.|
|rhs|The entity type field to act as the right hand side in the comparison.|
|lhsUseSpecific|Whether the left hand side field is acting as a specific value or a wildcard.|
|rhsUseSpecific|Whether the right hand side field is acting as a specific value or a wildcard.|

|Returns|
|---|
|A boolean specifying whether or not the lhs is less than the rhs.|

[Back to Top](#entity-type-editor)

---

### FillWildcards

```c#
public EntityTypeEditor FillWildcards(
    EntityTypeEditor WildcardFiller
)
```

Utilized for wildcard Entity Types. Replaces wildcard placeholders with actual values.

|Parameter|Description|
|---|---|
|WildcardFiller|The [EntityTypeEditor](#entity-type-editor) to use to replace the wildcard placeholders.|

|Returns|
|---|
|An [EntityTypeEditor](#entity-type-editor) without and wildcard placeholders.|

[Back to Top](#entity-type-editor)

---

### GetHashCode

```c#
public override int GetHashCode()
```

Converts an Entity Type to be usable as a hash

|Returns|
|---|
|The int hash of this [EntityTypeEditor](#entity-type-editor).|

[Back to Top](#entity-type-editor)

---

### HasWildcards

```c#
public bool HasWildcards()
```

Utilized for determining if an entity type has any wildcard values in it.

|Returns|
|---|
|A boolean specifying whether or not the entity type has any wildcards values in it.|

[Back to Top](#entity-type-editor)

---

### Equals

```c#
public bool Equals(
    EntityTypeEditor Other
)
```

Checks if the given [EntityTypeEditor](#entity-type-editor) is equal to this.

|Parameter|Description|
|---|---|
|Other|The [EntityTypeEditor](#entity-type-editor) to check for equivalence.|

|Returns|
|---|
|Whether or not the given [EntityTypeEditor](#entity-type-editor) is equal to this.|

[Back to Top](#entity-type-editor)

---

### LessThan

```c#
public bool LessThan(
    EntityTypeEditor Other
)
```

Checks if this is less than the given [EntityTypeEditor](#entity-type-editor).

|Parameter|Description|
|---|---|
|Other|The [EntityTypeEditor](#entity-type-editor) to check.|

|Returns|
|---|
|Whether or not this is less than the given [EntityTypeEditor](#entity-type-editor).|

[Back to Top](#entity-type-editor)

---

### ToEntityType

```c#
public EntityType toEntityType()
```

Converts the [EntityTypeEditor](#entity-type-editor) to a DIS Entity Type.

|Returns|
|---|
|The DIS Entity Type representation of the Entity Type Editor.|

[Back to Top](#entity-type-editor)

---

### ToString

```c#
public override string ToString()
```

Converts the [EntityTypeEditor](#entity-type-editor) to a string.

|Returns|
|---|
|The string representation of the Entity Type Editor.|

[Back to Top](#entity-type-editor)

---

### operator==

```c#
public static bool operator ==
(
    EntityTypeEditor lhs,
    EntityTypeEditor rhs
)
```

Overloads the == operator. Compares two Entity Types to see if they are equal.

|Parameter|Description|
|---|---|
|lhs|The [EntityTypeEditor](#entity-type-editor) to have on the left hand side of the comparison.|
|rhs|The [EntityTypeEditor](#entity-type-editor) to have on the right hand side of the comparison.|

|Returns|
|---|
|Whether or not the two passed [EntityTypeEditors](#entity-type-editor) are equivalent.|

[Back to Top](#entity-type-editor)

---

### operator!=

```c#
public static bool operator !=
(
    EntityTypeEditor lhs,
    EntityTypeEditor rhs
)
```

Overloads the != operator. Compares two Entity Types to see if they are not equal.

|Parameter|Description|
|---|---|
|lhs|The [EntityTypeEditor](#entity-type-editor) to have on the left hand side of the comparison.|
|rhs|The [EntityTypeEditor](#entity-type-editor) to have on the right hand side of the comparison.|

|Returns|
|---|
|Whether or not the two passed [EntityTypeEditors](#entity-type-editor) are not equivalent.|

[Back to Top](#entity-type-editor)

---

### operator<

```c#
public static bool operator <
(
    EntityTypeEditor lhs,
    EntityTypeEditor rhs
)
```

Overloads the < operator. Compares two Entity Types to see if this Entity Type is less than the passed Entity Type.

|Parameter|Description|
|---|---|
|lhs|The [EntityTypeEditor](#entity-type-editor) to have on the left hand side of the comparison.|
|rhs|The [EntityTypeEditor](#entity-type-editor) to have on the right hand side of the comparison.|

|Returns|
|---|
|Whether or not the lhs [EntityTypeEditor](#entity-type-editor) is less than the rhs [EntityTypeEditor](#entity-type-editor).|

[Back to Top](#entity-type-editor)

---

### operator>

```c#
public static bool operator >
(
    EntityTypeEditor lhs,
    EntityTypeEditor rhs
)
```

Overloads the > operator. Compares two Entity Types to see if this Entity Type is greater than the passed Entity Type.

|Parameter|Description|
|---|---|
|lhs|The [EntityTypeEditor](#entity-type-editor) to have on the left hand side of the comparison.|
|rhs|The [EntityTypeEditor](#entity-type-editor) to have on the right hand side of the comparison.|

|Returns|
|---|
|Whether or not the lhs [EntityTypeEditor](#entity-type-editor) is greater than the rhs [EntityTypeEditor](#entity-type-editor).|

[Back to Top](#entity-type-editor)

---

### operator<=

```c#
public static bool operator <=
(
    EntityTypeEditor lhs,
    EntityTypeEditor rhs
)
```

Overloads the <= operator. Compares two Entity Types to see if this Entity Type is less than or equal to the passed Entity Type.

|Parameter|Description|
|---|---|
|lhs|The [EntityTypeEditor](#entity-type-editor) to have on the left hand side of the comparison.|
|rhs|The [EntityTypeEditor](#entity-type-editor) to have on the right hand side of the comparison.|

|Returns|
|---|
|Whether or not the lhs [EntityTypeEditor](#entity-type-editor) is less than or equal to the rhs [EntityTypeEditor](#entity-type-editor).|

[Back to Top](#entity-type-editor)

---

### operator>=

```c#
public static bool operator >=
(
    EntityTypeEditor lhs,
    EntityTypeEditor rhs
)
```

Overloads the >= operator. Compares two Entity Types to see if this Entity Type is greater than or equal to the passed Entity Type.

|Parameter|Description|
|---|---|
|lhs|The [EntityTypeEditor](#entity-type-editor) to have on the left hand side of the comparison.|
|rhs|The [EntityTypeEditor](#entity-type-editor) to have on the right hand side of the comparison.|

|Returns|
|---|
|Whether or not the lhs [EntityTypeEditor](#entity-type-editor) is greater than or equal to the rhs [EntityTypeEditor](#entity-type-editor).|

[Back to Top](#entity-type-editor)

---
