# DIS Enumeration Mappings

DIS Enumeration Mappings. Used to set up mappings between DIS Entity Types and their associated Unity game objects.

```c#
public class DISEnumerationMappings 
  : ScriptableObject
```

## Includes

* [System.Collections.Generic](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic?view=net-7.0)
* [UnityEngine](https://docs.unity3d.com/ScriptReference/)

[Back to Top](#dis-enumeration-mappings)

---

## Members

|Access||Type|Name|Description|
|---|---|---:|---|---|
|Public||List<[EntityTypeMapping](./EntityTypeMapping)\>|[EntityTypeMappings](#entitytypemappings)|The mapping between DIS Entity IDs and corresponding entity actors.|

[Back to Top](#dis-enumeration-mappings)

---

## Details

### EntityTypeMappings

```c#
public List<EntityTypeMapping> EntityTypeMappings
```

The mapping between DIS Entity IDs and corresponding entity actors.

[Back to Top](#dis-enumeration-mappings)

---
