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

[Back to Top](#entity-type-editor)

---

## Constructors

|Name|Description|
|---|---|
|[EntityTypeEditor](#entitytypeeditor)()|Default constructor|

## Functions

|Access||Return|Name|Description|
|---|---|---:|---|---|
|Public||void|[fromEntityType](#fromentitytype)([EntityType](https://github.com/open-dis/open-dis-csharp/blob/master/CsharpDis6/OpenDis/Dis1998/Generated/EntityType.cs) EntityTypeIn)|Converts the DIS Entity Type to an [EntityTypeEditor](#entity-type-editor).|
|Public||[EntityType](https://github.com/open-dis/open-dis-csharp/blob/master/CsharpDis6/OpenDis/Dis1998/Generated/EntityType.cs)|[toEntityType](#toentitytype)()|Converts the [EntityTypeEditor](#entity-type-editor) to a DIS Entity Type.|
|Public|override|string|[ToString](#tostring)()|Converts the [EntityTypeEditor](#entity-type-editor) to a string.|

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

### EntityTypeEditor

```c#
EntityTypeEditor()
```

Default constructor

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
