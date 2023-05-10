# Entity Type Mapping

Houses variables used to map DIS Entity Types to Unity game objects.

```c#
public class EntityTypeMapping
```

## Includes

* [System.Collections.Generic](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic?view=net-7.0)
* [UnityEngine](https://docs.unity3d.com/ScriptReference/)

[Back to Top](#entity-type-mapping)

---

## Members

|Access||Type|Name|Description|
|---|---|---:|---|---|
|Public||List<[EntityTypeEditor](./EntityTypeEditor)>|[entityTypes](#entitytypes)|List of entity types this mapping is tied to.|
|Public||string|[friendlyName](#friendlyname)|The friendly name used to describe this entity type mapping.|
|Public||[GameObject](https://docs.unity3d.com/ScriptReference/GameObject.html)|[gameObject](#gameobject)|The Unity game object that the related entity types are mapped to.|

[Back to Top](#entity-type-mapping)

---

## Details

### EntityTypes

```c#
public List<EntityTypeEditor> entityTypes
```

List of entity types this mapping is tied to.

[Back to Top](#entity-type-mapping)

---

### FriendlyName

```c#
public string friendlyName
```

The friendly name used to describe this entity type mapping.

[Back to Top](#entity-type-mapping)

---

### GameObject

```c#
public GameObject gameObject
```

The Unity game object that the related entity types are mapped to.

[Back to Top](#entity-type-mapping)

---
