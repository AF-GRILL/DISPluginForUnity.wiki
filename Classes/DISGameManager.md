# DIS Game Manager

The DIS Game Manager contains the main portion of logic for the GRILL DIS plugin.
It handles the tracking of DIS Entities in the game, spawning of new ones, and delegation of DIS packets to the appropriate DIS Entity.
It also provides the main interface in the Inspector panel in Unity for users to modify DIS settings in.

```c#
public class DISGameManager 
    : MonoBehaviour
```

## Includes

* [OpenDis.Dis1998](https://github.com/open-dis/open-dis-csharp/tree/master/CsharpDis6/OpenDis/Dis1998)
* [System](https://learn.microsoft.com/en-us/dotnet/api/system?view=net-8.0)
* [System.Collections.Generic](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic?view=net-7.0)
* [UnityEngine](https://docs.unity3d.com/ScriptReference/)
* [UnityEngine.Events](https://docs.unity3d.com/ScriptReference/)

[Back to Top](#dis-game-manager)

---

## Members

|Access||Type|Name|Description|
|---|---|---:|---|---|
|Public||int|[ApplicationID](#applicationid)|The Application ID of this application instance|
|Public||[GameObject](https://docs.unity3d.com/ScriptReference/GameObject.html)|[DISEntityParentContainer](#disentityparentcontainer)|The parent container that spawned DIS entities should be placed in.|
|Public||[DISEnumerationMappings](./DISEnumerationMappings)|[DISEnumerationMapping](#disenumerationmapping)|The mapping between DIS Entity IDs and corresponding entity actors|
|Private||Dictionary\<UInt64, [GameObject](https://docs.unity3d.com/ScriptReference/GameObject.html)\>|[entityIDDictionary](#entityiddictionary)|Dictionary that contains all mappings between entity IDs and their associated Unity game objects.|
|Private||Dictionary\<UInt64, [GameObject](https://docs.unity3d.com/ScriptReference/GameObject.html)\>|[entityTypeDictionary](#entitytypedictionary)|Dictionary that contains all mappings between entity types and their associated Unity game objects.|
|Private||Dictionary\<[EntityTypeEditor](./EntityTypeEditor), [GameObject](https://docs.unity3d.com/ScriptReference/GameObject.html)\>|[entityTypeWildcardDictionary](#entitytypewildcarddictionary)|The mapping between DIS Wildcards and corresponding entity actors|
|Public||int|[ExerciseID](#exerciseid)|The Exercise ID of the DIS sim|
|Private||[GeoreferenceSystem](./GeoreferenceSystem)|[georeferenceScript](#georeferencescript)|A reference to the georeference script.|
|Public||int|[SiteID](#siteid)|The Site ID of this application instance|

[Back to Top](#dis-game-manager)

---

## Constructors

|Name|Description|
|---|---|
|[DISGameManager](#disgamemanager)()|Default constructor|

## Events

|Event Type|Event Name|Description|
|---|---|---|
|[UnityEvent](https://docs.unity3d.com/ScriptReference/Events.UnityEvent.html)<[GameObject](https://docs.unity3d.com/ScriptReference/GameObject.html), [EntityStatePdu](https://github.com/open-dis/open-dis-csharp/blob/master/CsharpDis6/OpenDis/Dis1998/Generated/EntityStatePdu.cs)>|[e_CreateDISEntity](#e_createdisentity)|Called when a new DIS entity is created in Unity.|
|[UnityEvent](https://docs.unity3d.com/ScriptReference/Events.UnityEvent.html)<[GameObject](https://docs.unity3d.com/ScriptReference/GameObject.html), [EDestroyCode](../Enums/DestroyCode)>|[e_DestroyDISEntity](#e_destroydisentity)|Called after a DIS entity is destroyed in Unity.|
|[UnityEvent](https://docs.unity3d.com/ScriptReference/Events.UnityEvent.html)<[DetonationPDU](https://github.com/open-dis/open-dis-csharp/blob/master/CsharpDis6/OpenDis/Dis1998/Generated/DetonationPdu.cs)|[OnNoSpecificEntityDetonationPDUReceived](#onnospecificentitydetonationpdureceived)|Called after a Detonation PDU with NO_SPECIFIC_ENTITY as its Munition ID is received. Passes the Detonation PDU as a parameter.|

## Functions

|Access||Return|Name|Description|
|---|---|---:|---|---|
|Public||bool|[AddDISEntityToMap](#adddisentitytomap)([EntityID](https://github.com/open-dis/open-dis-csharp/blob/master/CsharpDis6/OpenDis/Dis1998/Generated/EntityID.cs) EntityIDToAdd, [GameObject](https://docs.unity3d.com/ScriptReference/GameObject.html) gameObjectToMapTo)|Adds a new entry to the DIS Entity map|
|Private||void|[Awake](#awake)()|Awake is called when the script instance is being loaded.|
|Private||[DISReceiveComponent](./DISReceiveComponent)|[GetAssociatedDISReceiveComponent](#getassociateddisreceivecomponent)([EntityID](https://github.com/open-dis/open-dis-csharp/blob/master/CsharpDis6/OpenDis/Dis1998/Generated/EntityID.cs) EntityIDIn)|Retrieves the DISReceiveComponent attached to the actor of the given ID|
|Private||void|[InitializeEntityTypeMappings](#initializeentitytypemappings)|Initializes the [entityTypeDictionary](#entitytypedictionary) dictionary.|
|Public||bool|[RemoveDISEntityFromMap](#removedisentityfrommap)([EntityID](https://github.com/open-dis/open-dis-csharp/blob/master/CsharpDis6/OpenDis/Dis1998/Generated/EntityID.cs) EntityIDToRemove)|Removes the entry correlating to the given Entity ID from the DIS Entity map|
|Private||[GameObject](https://docs.unity3d.com/ScriptReference/GameObject.html)|[SpawnOrGetGameObjectFromEntityStatePDU](#spawnorgetgameobjectfromentitystatepdu)([EntityStatePdu](https://github.com/open-dis/open-dis-csharp/blob/master/CsharpDis6/OpenDis/Dis1998/Generated/EntityStatePdu.cs) EntityStatePDUIn)|Spawns a new Unreal actor for given Entity State PDU if mapping exists|

[Back to Top](#dis-game-manager)

---

## Details

### ApplicationID

```c#
int ApplicationID = 0
```

The Application ID of this application instance. Valid Application IDs range from 0 to 65535.

[Back to Top](#dis-game-manager)

---

### DISEntityParentContainer

```c#
public GameObject DISEntityParentContainer
```

The parent container that spawned DIS entities should be placed in.

[Back to Top](#dis-game-manager)

---

### DISEnumerationMapping

```c#
public DISEnumerationMappings DISEnumerationMapping
```

The mapping between DIS Entity IDs and corresponding entity actors.

[Back to Top](#dis-game-manager)

---

### EntityIDDictionary

```c#
private Dictionary<UInt64, GameObject> entityIDDictionary
```

Dictionary that contains all mappings between entity IDs and their associated Unity game objects.

[Back to Top](#dis-game-manager)

---

### EntityTypeDictionary

```c#
private Dictionary<UInt64, GameObject> entityTypeDictionary
```

Dictionary that contains all mappings between entity types and their associated Unity game objects.

[Back to Top](#dis-game-manager)

---

### EntityTypeWildcardDictionary

```c#
private Dictionary<EntityTypeEditor, GameObject> entityTypeDictionary
```

The mapping between DIS Wildcards and corresponding entity actors

[Back to Top](#dis-game-manager)

---

### ExerciseID

```c#
public int ExerciseID
```

The Exercise ID of the DIS sim. Valid Exercise IDs range from 0 to 255.

[Back to Top](#dis-game-manager)

---

### GeoreferenceScript

```c#
private GeoreferenceSystem georeferenceScript
```

A reference to the georeference script.

[Back to Top](#dis-game-manager)

---

### SiteID

```c#
public int SiteID = 0
```

The Site ID of this application instance. Valid Site IDs range from 0 to 65535.

[Back to Top](#dis-game-manager)

---

### DISGameManager

```c#
public ADISGameManager()
```

Default constructor.

[Back to Top](#dis-game-manager)

---

### e_CreateDISEntity

```c#
public UnityEvent<GameObject, EntityStatePdu> e_CreateDISEntity
```

Called when a new DIS entity is created in Unity.

|Parameter|Description|
|---|---|
|GameObject|The Unity game object that was spawned.|
|EntityStatePdu|The Entity State PDU that spawned the game object.|

[Back to Top](#dis-game-manager)

---

### e_DestroyDISEntity

```c#
public UnityEvent<GameObject, EDestroyCode> e_DestroyDISEntity
```

Called after a DIS entity is destroyed in Unity.

|Parameter|Description|
|---|---|
|GameObject|The Unity game object that was destroyed.|
|EDestroyCode|The cause of the Unity game object being destroyed.|

[Back to Top](#dis-game-manager)

---

### OnNoSpecificEntityDetonationPDUReceived

```c#
public UnityEvent<DetonationPdu> OnNoSpecificEntityDetonationPDUReceived
```

Called after a Detonation PDU with NO_SPECIFIC_ENTITY as its Munition ID is received. Passes the Detonation PDU as a parameter.

|Parameter|Description|
|---|---|
|DetonationPdu|The Detonation PDU to be passed to the listeners.|

[Back to Top](#dis-game-manager)

---

### AddDISEntityToMap

```c#
public bool AddDISEntityToMap
(
    EntityID entityIDToAdd,
    GameObject gameObjectToMapTo
)
```

Adds a new entry to the DIS Entity map.

|Parameter|Description|
|---|---|
|entityIDToAdd|The Entity ID to key the given entity under in the map|
|gameObjectToMapTo|The entity to add to the entity map|

|Returns|
|---|
|True if the addition to the map was successful|

[Back to Top](#dis-game-manager)

---

### Awake

```c#
private void Awake()
```

Awake is called when the script instance is being loaded.

<https://docs.unity3d.com/ScriptReference/MonoBehaviour.Awake.html>

[Back to Top](#dis-game-manager)

---

### GetAssociatedDISReceiveComponent

```c#
public DISReceiveComponent GetAssociatedDISReceiveComponent
(
    EntityID EntityIDIn
)
```

Retrieves the DISReceiveComponent attached to the actor of the given ID.

|Parameter|Description|
|---|---|
|EntityIDIn|The entity ID of the target actor|

|Returns|
|---|
|The DISReceiveComponent attached to the actor of the given ID|

[Back to Top](#dis-game-manager)

---

### InitializeEntityTypeMappings

```c#
private void InitializeEntityTypeMappings()
```

Initializes the [entityTypeDictionary](#entitytypedictionary) dictionary.

[Back to Top](#dis-game-manager)

---

### RemoveDISEntityFromMap

```c#
public bool RemoveDISEntityFromMap
(
    EntityID EntityIDToRemove
)
```

Removes the entry correlating to the given Entity ID from the DIS Entity map.

|Parameter|Description|
|---|---|
|EntityIDToRemove|The Entity ID of the DIS entity that needs removed from the entity map|

|Returns|
|---|
|True if an entry was removed, false otherwise|

[Back to Top](#dis-game-manager)

---

### SpawnOrGetGameObjectFromEntityStatePDU

```c#
public GameObject SpawnOrGetGameObjectFromEntityStatePDU
(
    EntityStatePdu entityStatePdu
)
```

Spawns a new Unreal actor for given Entity State PDU if mapping exists.

|Parameter|Description|
|---|---|
|entityStatePdu|The entity state PDU representing the entity to spawn|

|Returns|
|---|
|The Unity game object that was spawned or retrieved.|

[Back to Top](#dis-game-manager)

---
