# Entity ID Editor

Used to allow DIS Entity IDs to be shown in the Unity Inspector panel. Houses variables contained in a DIS Entity ID.

```c#
public class EntityIDEditor
```

## Includes

* [OpenDis.Dis1998](https://github.com/open-dis/open-dis-csharp/tree/master/CsharpDis6/OpenDis/Dis1998)
* [System.Text](https://learn.microsoft.com/en-us/dotnet/api/system.text?view=net-8.0)

[Back to Top](#entity-id-editor)

---

## Members

|Access||Type|Name|Description|
|---|---|---:|---|---|
|Public||byte|[application](#application)|The application ID.|
|Public|const|string|[DELIMITER_PERIOD](#delimiter_period)|Constant field that contains a the "." character.|
|Public||byte|[entity](#entity)|The entity ID.|
|Public||byte|[site](#site)|The site ID.|

[Back to Top](#entity-id-editor)

---

## Constructors

|Name|Description|
|---|---|
|[EntityIDEditor](#entityideditor)()|Default constructor|

## Functions

|Access||Return|Name|Description|
|---|---|---:|---|---|
|Public||void|[fromEntityID](#fromentityid)([EntityID](https://github.com/open-dis/open-dis-csharp/blob/master/CsharpDis6/OpenDis/Dis1998/Generated/EntityID.cs) EntityIDIn)|Converts the DIS Entity ID to an [EntityIDEditor](#entity-id-editor).|
|Public||[EntityID](https://github.com/open-dis/open-dis-csharp/blob/master/CsharpDis6/OpenDis/Dis1998/Generated/EntityID.cs)|[toEntityID](#toentityid)()|Converts the [EntityIDEditor](#entity-id-editor) to a DIS Entity ID.|
|Public|override|string|[ToString](#tostring)()|Converts the [EntityIDEditor](#entity-id-editor) to a string.|

[Back to Top](#entity-id-editor)

---

## Details

### Application

```cpp
int32 Application
```

The Application ID.

[Back to Top](#entity-id-editor)

---

### DELIMITER_PERIOD

```c#
public const string DELIMITER_PERIOD = "."
```

Constant field that contains a the "." character.

[Back to Top](#entity-id-editor)

---

### Entity

```cpp
int32 Entity
```

The Entity ID.

[Back to Top](#entity-id-editor)

---

### Site

```cpp
int32 Site
```

The Site ID.

[Back to Top](#entity-id-editor)

---

### EntityIDEditor

```c#
EntityIDEditor()
```

Default constructor

[Back to Top](#entity-id-editor)

---

### FromEntityID

```c#
public void fromEntityID
(
    EntityID EntityIDIn
)
```

Converts the DIS Entity ID to an [EntityIDEditor](#entity-id-editor).

|Parameter|Description|
|---|---|
|EntityIDIn|The DIS Entity ID to convert.|

[Back to Top](#entity-id-editor)

---

### ToEntityID

```c#
public EntityID toEntityID()
```

Converts the [EntityIDEditor](#entity-id-editor) to a DIS Entity ID.

|Returns|
|---|
|The DIS Entity ID representation of the Entity ID Editor.|

[Back to Top](#entity-id-editor)

---

### ToString

```c#
public override string ToString()
```

Converts the [EntityIDEditor](#entity-id-editor) to a string.

|Returns|
|---|
|The string representation of the Entity ID Editor.|

[Back to Top](#entity-id-editor)

---
