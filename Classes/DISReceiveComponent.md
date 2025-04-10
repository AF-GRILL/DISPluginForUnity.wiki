# DIS Receive Component

The DISReceiveComponent handles basic receiving DIS functionality.  
It should be attached to actors where receiving DIS is desired.  

By default the DISReceiveComponent offers packet handling for the associated DIS entity,  
basic dead reckoning, basic ground clamping, and maintains a living list of appropriate  
DIS variables (such as Entity ID).  

```c#
public class DISReceiveComponent 
  : MonoBehaviour
```

## Includes

* [GlmSharp](https://github.com/Philip-Trettner/GlmSharp)
* [OpenDis.Dis1998](https://github.com/open-dis/open-dis-csharp/tree/master/CsharpDis6/OpenDis/Dis1998)
* [System](https://learn.microsoft.com/en-us/dotnet/api/system?view=net-8.0)
* [System.Collections](https://learn.microsoft.com/en-us/dotnet/api/system.collections?view=net-7.0)
* [UnityEngine](https://docs.unity3d.com/ScriptReference/)
* [UnityEngine.Events](https://docs.unity3d.com/ScriptReference/)

[Back to Top](#dis-receive-component)

---

## Members

|Access||Type|Name|Description|
|---|---|---:|---|---|
|Public||bool|[ApplyToOwner](#applytoowner)|To automatically apply entity states to the owner actor.|
|Public||[FEntityID](../Structs/EntityID)|[CurrentEntityID](#currententityid)|A unique identifier to this entity in the sim.|
|Public||[EntityTypeEditor](./EntityTypeEditor)|[CurrentEntityType](#currententitytype)|Specifies the kind of entity, the country of design, the domain, the specific identification of the entity, and any extra information necessary for describing the entity|
|Public||float|[DeadReckoningSmoothingPeriodSeconds](#deadreckoningsmoothingperiodseconds)|Number of seconds to smooth between dead reckoned information and packet information if dead reckoning is enabled|
|Private||float|[DeltaTimeSinceLastPDU](#deltatimesincelastpdu)|The time in seconds since the last PDU was received|
|Public||float|[DISCullingDistance](#discullingdistance)|The distance in Unity units from the camera that culling should begin happening|
|Private||[Coroutine](https://docs.unity3d.com/ScriptReference/Coroutine.html)|[DISHeartbeatCoroutine](#disheartbeatcoroutine)|A reference to the coroutine that checks whether or not the DIS entity has timed out.|
|Public||[DISGameManager](./DISGameManager)|[disGameManagerScript](#disgamemanagerscript)|A reference to the [DISGameManager](./DISGameManager) script|
|Public||[EDISCullingMode](../Enums/DISCullingMode)|DISCullingMode|Determines what all DIS info should be culled|
|Public||float|[DISTimeoutSeconds](#distimeoutseconds)|The time to live for the entity. Gets reset every time a new Entity State PDU is received by the sim|
|Private||[Vector3Double](https://github.com/open-dis/open-dis-csharp/blob/master/CsharpDis6/OpenDis/Dis1998/Generated/Vector3Double.cs)|[EntityECEFLocationDifference](#entityeceflocationdifference)|The difference between the entity's current and previous ECEF locations|
|Public||[EForceID](../Enums/ForceID)|[EntityForceID](#entityforceid)|The Force ID of the associated entity. Specifies the team or side the DIS entity is on|
|Public||string|[EntityMarking](#entitymarking)|A friendly name for the DIS entity|
|Private||[Vector3](https://docs.unity3d.com/ScriptReference/Vector3.html)|[EntityRotationDifference](#entityrotationdifference)|The difference between the entity's current and previous rotations|
|Private||[GeoReferenceSystem](./GeoreferenceSystem)|[georeferenceScript](#georeferencescript)|A reference to the [GeoreferenceSystem](./GeoreferenceSystem) script.|
|Public||[LayerMask](https://docs.unity3d.com/ScriptReference/LayerMask.html)|[GroundClampingCollisionLayer](#groundclampingcollisionlayer)|The layer mask to use for ground clamping|
|Public||DateTime|[LatestEntityStatePDUTimestamp](#latestentitystatepdutimestamp)|The timestamp that the most recent Entity State PDU was received at by the DISComponent|
|Public||[EntityStatePdu](https://github.com/open-dis/open-dis-csharp/blob/master/CsharpDis6/OpenDis/Dis1998/Generated/EntityStatePdu.cs)|[MostRecentDeadReckoningPDU](#mostrecentdeadreckoningpdu)|The most recent Dead Reckoned Entity State PDU that has been calculated|
|Public||[EntityStatePdu](https://github.com/open-dis/open-dis-csharp/blob/master/CsharpDis6/OpenDis/Dis1998/Generated/EntityStatePdu.cs)|[MostRecentEntityStatePDU](#mostrecententitystatepdu)|The most recent Entity State PDU that has been received|
|Private||int|[NumberEntityStatePDUsReceived](#numberentitystatepdusreceived)|The number of entity state pdus that have been received for this entity|
|Public||bool|[PerformDeadReckoning](#performdeadreckoning)|Whether or not dead reckoning should be performed for this entity|
|Public||bool|[PerformDeadReckoningSmoothing](#performdeadreckoningsmoothing)|Whether or not dead reckoning should be locally smoothed for this entity|
|Public||[EGroundClampingMode](../Enums/GroundClampingMode)|[PerformGroundClamping](#performgroundclamping)|Determines how this entity should be ground clamped|
|Public||bool|[SpawnedFromNetwork](#spawnedfromnetwork)|Whether or not the associated entity was spawned by the network or not|

[Back to Top](#dis-receive-component)

---

## Events

|Event Type|Event Name|Description|
|---|---|---|
|[UnityEvent](https://docs.unity3d.com/ScriptReference/Events.UnityEvent.html)<[EntityStatePdu](https://github.com/open-dis/open-dis-csharp/blob/master/CsharpDis6/OpenDis/Dis1998/Generated/EntityStatePdu.cs)>|[OnDeadReckoningUpdate](#ondeadreckoningupdate)|Passes out an Entity State PDU with updated dead reckoning variables as a parameter|
|[UnityEvent](https://docs.unity3d.com/ScriptReference/Events.UnityEvent.html)<[DesignatorPdu](https://github.com/open-dis/open-dis-csharp/blob/master/CsharpDis6/OpenDis/Dis1998/Generated/DesignatorPdu.cs)>|[OnDesignatorPDUProcessed](#ondesignatorpduprocessed)|Called after a Designator PDU is processed|
|[UnityEvent](https://docs.unity3d.com/ScriptReference/Events.UnityEvent.html)<[DetonationPdu](https://github.com/open-dis/open-dis-csharp/blob/master/CsharpDis6/OpenDis/Dis1998/Generated/DetonationPdu.cs)>|[OnDetonationPDUProcessed](#ondetonationpduprocessed)|Called after a Detonation PDU is processed|
|[UnityEvent](https://docs.unity3d.com/ScriptReference/Events.UnityEvent.html)<[ElectronicEmissionsPdu](https://github.com/open-dis/open-dis-csharp/blob/master/CsharpDis6/OpenDis/Dis1998/Generated/ElectronicEmissionsPdu.cs)>|[OnElectronicEmissionsPDUProcessed](#onelectronicemissionspduprocessed)|Called after an Electronic Emissions PDU is processed|
|[UnityEvent](https://docs.unity3d.com/ScriptReference/Events.UnityEvent.html)<[EntityStatePdu](https://github.com/open-dis/open-dis-csharp/blob/master/CsharpDis6/OpenDis/Dis1998/Generated/EntityStatePdu.cs)>|[OnEntityStatePDUProcessed](#onentitystatepduprocessed)|Called after an Entity State PDU is processed|
|[UnityEvent](https://docs.unity3d.com/ScriptReference/Events.UnityEvent.html)<[EntityStateUpdatePdu](https://github.com/open-dis/open-dis-csharp/blob/master/CsharpDis6/OpenDis/Dis1998/Generated/EntityStateUpdatePdu.cs)>|[OnEntityStateUpdatePDUProcessed](#onentitystateupdatepduprocessed)|Called after an Entity State Update PDU is processed|
|[UnityEvent](https://docs.unity3d.com/ScriptReference/Events.UnityEvent.html)<[FirePdu](https://github.com/open-dis/open-dis-csharp/blob/master/CsharpDis6/OpenDis/Dis1998/Generated/FirePdu.cs)>|[OnFirePDUProcessed](#onfirepduprocessed)|Called after a Fire PDU is processed|
|[UnityEvent](https://docs.unity3d.com/ScriptReference/Events.UnityEvent.html)<[Vector3](https://docs.unity3d.com/ScriptReference/Vector3.html), [Quaternion](https://docs.unity3d.com/ScriptReference/Quaternion.html)>|[OnGroundClampingUpdate](#ongroundclampingupdate)|Called after Ground Clamping is performed by the component.|
|[UnityEvent](https://docs.unity3d.com/ScriptReference/Events.UnityEvent.html)<[RemoveEntityPdu](https://github.com/open-dis/open-dis-csharp/blob/master/CsharpDis6/OpenDis/Dis1998/Generated/RemoveEntityPdu.cs)>|[OnRemoveEntityPDUProcessed](#onremoveentitypduprocessed)|Called after a RemoveEntity PDU is processed|
|[UnityEvent](https://docs.unity3d.com/ScriptReference/Events.UnityEvent.html)<[SignalPdu](https://github.com/open-dis/open-dis-csharp/blob/master/CsharpDis6/OpenDis/Dis1998/Generated/SignalPdu.cs)>|[OnSignalPDUProcessed](#onsignalpduprocessed)|Called after a Signal PDU is processed|
|[UnityEvent](https://docs.unity3d.com/ScriptReference/Events.UnityEvent.html)<[StartResumePdu](https://github.com/open-dis/open-dis-csharp/blob/master/CsharpDis6/OpenDis/Dis1998/Generated/StartResumePdu.cs)>|[OnStartResumePDUProcessed](#onstartresumepduprocessed)|Called after a Start/Resume PDU is processed|
|[UnityEvent](https://docs.unity3d.com/ScriptReference/Events.UnityEvent.html)<[StopFreezePdu](https://github.com/open-dis/open-dis-csharp/blob/master/CsharpDis6/OpenDis/Dis1998/Generated/StopFreezePdu.cs)>|[OnStopFreezePDUProcessed](#onstopfreezepduprocessed)|Called after a Stop/Freeze PDU is processed|

## Functions

|Access||Return|Name|Description|
|---|---|---:|---|---|
|Public||void|[ApplyToOwnerIfActivated](#applytoownerifactivated)([EntityStatePdu](https://github.com/open-dis/open-dis-csharp/blob/master/CsharpDis6/OpenDis/Dis1998/Generated/EntityStatePdu.cs) StatePDU)|Applies the location and rotation to the given Entity State PDU to the owning actor|
|||IEnumerator|[DelayedDestroy](#delayeddestroy)(float timeToDelay)|Responsible for destroying a DIS entity that times out.|
|Public||void|[DoDeadReckoning](#dodeadreckoning)(float DeltaTime)|Calculates the dead reckoned PDU with given time DeltaTime|
|Public|virtual|void|[GroundClamping](#groundclamping)()|Clamps an entity to the ground|
|Public||void|[HandleDesignatorPDU](#handledesignatorpdu)([DesignatorPdu](https://github.com/open-dis/open-dis-csharp/blob/master/CsharpDis6/OpenDis/Dis1998/Generated/DesignatorPdu.cs) DesignatorPDUIn)|Handles receipt of a new designator PDU|
|Public||void|[HandleDetonationPDU](#handledetonationpdu)([DetonationPdu](https://github.com/open-dis/open-dis-csharp/blob/master/CsharpDis6/OpenDis/Dis1998/Generated/DetonationPdu.cs) DetonationPDUIn)|Handles receipt of a new detonation PDU|
|||void|[HandleDISHeartbeat](#handledisheartbeat)()|Handles the coroutine responsible for timing out a DIS entity.|
|Public||void|[HandleElectronicEmissionsPDU](#handleelectronicemissionspdu)([ElectronicEmissionsPdu](https://github.com/open-dis/open-dis-csharp/blob/master/CsharpDis6/OpenDis/Dis1998/Generated/ElectronicEmissionsPdu.cs) NewElectronicEmissionsPDU)|Handles receipt of a new electronic emissions PDU|
|Public||void|[HandleEntityStatePDU](#handleentitystatepdu)([EntityStatePdu](https://github.com/open-dis/open-dis-csharp/blob/master/CsharpDis6/OpenDis/Dis1998/Generated/EntityStatePdu.cs) NewEntityStatePDU)|Handles receipt of a new entity state PDU|
|Public||void|[HandleEntityStateUpdatePDU](#handleentitystateupdatepdu)([EntityStatePdu](https://github.com/open-dis/open-dis-csharp/blob/master/CsharpDis6/OpenDis/Dis1998/Generated/EntityStatePdu.cs) NewEntityStateUpdatePDU)|Handles receipt of a new entity state update PDU|
|Public||void|[HandleFirePDU](#handlefirepdu)([FirePdu](https://github.com/open-dis/open-dis-csharp/blob/master/CsharpDis6/OpenDis/Dis1998/Generated/FirePdu.cs) FirePDUIn)|Handles receipt of a new fire PDU|
|||double|[Lerp](#lerp)(double a, double b, float t)|Returns a value that is a percentage of the way between two given values.|
|Public||void|[HandleRemoveEntityPDU](#handleremoveentitypdu)([RemoveEntityPdu](https://github.com/open-dis/open-dis-csharp/blob/master/CsharpDis6/OpenDis/Dis1998/Generated/RemoveEntityPdu.cs) RemoveEntityPDUIn)|Handles receipt of a new remove entity PDU|
|Public||void|[HandleSignalPDU](#handlesignalpdu)([SignalPdu](https://github.com/open-dis/open-dis-csharp/blob/master/CsharpDis6/OpenDis/Dis1998/Generated/SignalPdu.cs) SignalPDUIn)|Handles receipt of a new signal PDU|
|Public||void|[HandleStartResumePDU](#handlestartresumepdu)([StartResumePdu](https://github.com/open-dis/open-dis-csharp/blob/master/CsharpDis6/OpenDis/Dis1998/Generated/StartResumePdu.cs) StartResumePDUIn)|Handles receipt of a new start resume PDU|
|Public||void|[HandleStopFreezePDU](#handlestopfreezepdu)([StopFreezePdu](https://github.com/open-dis/open-dis-csharp/blob/master/CsharpDis6/OpenDis/Dis1998/Generated/StopFreezePdu.cs) StopFreezePDUIn)|Handles receipt of a new stop freeze PDU|
|||float|[MapRangeClamped](#maprangeclamped)(float Value, float InRangeA, float InRangeB, float OutRangeA, float OutRangeB)|Maps a given value between two numbers and clamps it to a given range.|
|Private||void|[OnDestroy](#ondestroy)()|This function is called when the MonoBehaviour will be destroyed.|
|Private||[EntityStatePdu](https://github.com/open-dis/open-dis-csharp/blob/master/CsharpDis6/OpenDis/Dis1998/Generated/EntityStatePdu.cs)|[SmoothDeadReckoning](#smoothdeadreckoning)([EntityStatePdu](https://github.com/open-dis/open-dis-csharp/blob/master/CsharpDis6/OpenDis/Dis1998/Generated/EntityStatePdu.cs) DeadReckonPDUToSmooth)|Smooths the dead reckoned PDUs over a set time frame|
|Private||void|[Start](#start)()|Start is called on the frame when a script is enabled just before any of the Update methods are called the first time.|
|Private||void|[Update](#update)()|Update is called every frame, if the MonoBehaviour is enabled.|
|||void|[UpdateCommoneEntityStateInfo](#updatecommonentitystateinfo)([EntityStatePdu](https://github.com/open-dis/open-dis-csharp/blob/master/CsharpDis6/OpenDis/Dis1998/Generated/EntityStatePdu.cs) NewEntityStatePDU)|Updates information from an entity state PDU to this actor|

[Back to Top](#dis-receive-component)

---

## Details

### ApplyToOwner

```c#
public bool ApplyToOwner = false
```

To automatically apply entity states to the owner actor.

[Back to Top](#dis-receive-component)

---

### CurrentEntityID

```c#
public FEntityID EntityID
```

The Entity ID of the associated entity. Each Entity ID should be unique to an entity in the sim.

[Back to Top](#dis-receive-component)

---

### CurrentEntityType

```c#
public EntityIDEditor EntityType
```

The Entity Type of the associated entity. Specifies the kind of entity, the country of design, the domain, the specific identification of the entity, and any extra information necessary for describing the entity.

[Back to Top](#dis-receive-component)

---

### DeadReckoningSmoothingPeriodSeconds

```c#
public float DeadReckoningSmoothingPeriodSeconds = 0.5f
```

Number of seconds to smooth between dead reckoned information and packet information if dead reckoning is enabled.

[Back to Top](#dis-receive-component)

---

### DeltaTimeSinceLastPDU

```c#
private float DeltaTimeSinceLastPDU = 0.0f
```

The time in seconds since the last PDU was received.

[Back to Top](#dis-receive-component)

---

### DISCullingDistance

```c#
public float DISCullingDistance = 0.0f
```

The distance in Unity units from the camera that culling should begin happening.

[Back to Top](#dis-receive-component)

---

### DISCullingMode

```c#
public EDISCullingMode DISCullingMode = EDISCullingMode.None
```

Determines what all DIS info should be culled. Allows for updates to happen less frequently for entities that aren't currently important.  
The distance that culling should happen is handled by the DISCullingDistance variable.

[Back to Top](#dis-receive-component)

---

### DISGameManagerScript

```c#
private Coroutine DISHeartbeatCoroutine
```

A reference to the [DISGameManager](./DISGameManager) script

[Back to Top](#dis-receive-component)

---

### DISHeartbeatCoroutine

```c#
public EDISCullingMode DISCullingMode = EDISCullingMode.None
```

A reference to the coroutine that checks whether or not the DIS entity has timed out.

[Back to Top](#dis-receive-component)

---

### DISTimeoutSeconds

```c#
public float DISTimeoutSeconds = 30.0f
```

The time to live for the entity. Gets reset every time a new Entity State PDU is received by the sim.

Range: [0, 3600]

[Back to Top](#dis-receive-component)

---

### EntityECEFLocationDifference

```c#
private Vector3Double EntityECEFLocationDifference
```

The difference between the entity's current and previous ECEF locations.

[Back to Top](#dis-receive-component)

---

### EntityForceID

```c#
public EForceID EntityForceID
```

The Force ID of the associated entity. Specifies the team or side the DIS entity is on.

[Back to Top](#dis-receive-component)

---

### EntityMarking

```c#
public string EntityMarking
```

The Entity Marking of the associated entity. Designates a friendly name for the DIS entity.  
Max of 11 characters should be used. If more than 11 are used, it will be truncated.

[Back to Top](#dis-receive-component)

---

### EntityRotationDifference

```c#
private Vector3 EntityRotationDifference
```

The difference between the entity's current and previous rotations.

[Back to Top](#dis-receive-component)

---

### GeoreferenceScript

```c#
public GeoreferenceSystem georeferenceScript
```

A reference to the [GeoreferenceSystem](./GeoreferenceSystem) script.

[Back to Top](#dis-receive-component)

---

### GroundClampingCollisionLayer

```c#
public LayerMask GroundClampingCollisionLayer = 1
```

The collision channel to use for ground clamping.

[Back to Top](#dis-receive-component)

---

### LatestEntityStatePDUTimestamp

```c#
public DateTime LatestEntityStatePDUTimestamp
```

The timestamp that the most recent Entity State PDU was received at by the DISComponent.

[Back to Top](#dis-receive-component)

---

### MostRecentDeadReckoningPDU

```c#
public EntityStatePdu MostRecentDeadReckoningPDU
```

The most recent Dead Reckoned Entity State PDU that has been calculated.

[Back to Top](#dis-receive-component)

---

### MostRecentEntityStatePDU

```c#
public EntityStatePdu MostRecentEntityStatePDU
```

The most recent Entity State PDU that has been received.

[Back to Top](#dis-receive-component)

---

### NumberEntityStatePDUsReceived

```c#
private int NumberEntityStatePDUsReceived = 0
```

The number of entity state pdus that have been received for this entity.

[Back to Top](#dis-receive-component)

---

### PerformDeadReckoning

```c#
public bool PerformDeadReckoning = true
```

Whether or not dead reckoning should be performed for this entity.

[Back to Top](#dis-receive-component)

---

### PerformDeadReckoningSmoothing

```c#
public bool PerformDeadReckoningSmoothing = true
```

Whether or not dead reckoning should be locally smoothed for this entity.

[Back to Top](#dis-receive-component)

---

### PerformGroundClamping

```c#
public EGroundClampingMode PerformGroundClamping = EGroundClampingMode.GroundClampWithDISOptions
```

Determines how this entity should be ground clamped.

[Back to Top](#dis-receive-component)

---

### SpawnedFromNetwork

```c#
public bool SpawnedFromNetwork = false
```

Whether or not the associated entity was spawned by the network or not.

[Back to Top](#dis-receive-component)

---

### OnDeadReckoningUpdate

```c#
public UnityEvent<EntityStatePdu> OnDeadReckoningUpdate
```

Called after a dead reckoning update is performed by the component.

|Parameter|Description|
|---|---|
|EntityStatePdu|The new dead reckoned Entity State PDU to be passed to the listeners.|

[Back to Top](#dis-receive-component)

---

### OnDesignatorPDUProcessed

```c#
public UnityEvent<DesignatorPdu> OnDesignatorPDUProcessed
```

Called after a Designator PDU is processed.

|Parameter|Description|
|---|---|
|DesignatorPDU|The Designator PDU to be passed to the listeners.|

[Back to Top](#dis-receive-component)

---

### OnDetonationPDUProcessed

```c#
public UnityEvent<DetonationPdu> OnDetonationPDUProcessed
```

Called after a Detonation PDU is processed.

|Parameter|Description|
|---|---|
|DetonationPDU|The Detonation PDU to be passed to the listeners.|

[Back to Top](#dis-receive-component)

---

### OnElectronicEmissionsPDUProcessed

```c#
public UnityEvent<ElectronicEmissionsPdu> OnElectronicEmissionsPDUProcessed
```

Called after an Electronic Emissions PDU is processed.

|Parameter|Description|
|---|---|
|ElectronicEmissionsPDU|The Electronic Emissions PDU to be passed to the listeners.|

[Back to Top](#dis-receive-component)

---

### OnEntityStatePDUProcessed

```c#
public UnityEvent<EntityStatePdu> OnEntityStatePDUProcessed
```

Called after an Entity State PDU is processed.

|Parameter|Description|
|---|---|
|EntityStatePDU|The Entity State PDU to be passed to the listeners.|

[Back to Top](#dis-receive-component)

---

### OnEntityStateUpdatePDUProcessed

```c#
public UnityEvent<EntityStateUpdatePdu> OnEntityStateUpdatePDUProcessed
```

Called after an Entity State Update PDU is processed.

|Parameter|Description|
|---|---|
|EntityStateUpdatePDU|The Entity State Update PDU to be passed to the listeners.|

[Back to Top](#dis-receive-component)

---

### OnFirePDUProcessed

```c#
public UnityEvent<FirePdu> OnFirePDUProcessed
```

Called after a Fire PDU is processed.

|Parameter|Description|
|---|---|
|FirePDU|The Fire PDU to be passed to the listeners.|

[Back to Top](#dis-receive-component)

---

### OnGroundClampingUpdate

```c#
public UnityEvent<Vector3, Quaternion> OnGroundClampingUpdate
```

Called after Ground Clamping is performed by the component.
Passes ground clamp position and rotation as parameters.

NOTE: Gets called after receiving Entity State PDUs or finishing Dead Reckoning Updates if Ground Clamping is enabled on the DISComponent.
Respective Entity State and Dead Reckoning events are called first. Implementing Ground Clamping location updates on top of these event may cause jitter in actor location.

|Parameter|Description|
|---|---|
|Vector3|The location the entity should be ground clamped to.|
|Quaternion|The roation the entity should have after ground clamping.|

[Back to Top](#dis-receive-component)

---

### OnRemoveEntityPDUProcessed

```c#
public UnityEvent<RemoveEntityPdu> OnRemoveEntityPDUProcessed
```

Called after a Remove Entity PDU is processed.

|Parameter|Description|
|---|---|
|RemoveEntityPDU|The Remove Entity PDU to be passed to the listeners.|

[Back to Top](#dis-receive-component)

---

### OnSignalPDUProcessed

```c#
public UnityEvent<SignalPdu> OnSignalPDUProcessed
```

Called after a Signal PDU is processed.

|Parameter|Description|
|---|---|
|SignalPDU|The Signal PDU to be passed to the listeners.|

[Back to Top](#dis-receive-component)

---

### OnStartResumePDUProcessed

```c#
public UnityEvent<StartResumePdu> OnStartResumePDUProcessed
```

Called after a Start/Resume PDU is processed.

|Parameter|Description|
|---|---|
|StartResumePDU|The Start Resume PDU to be passed to the listeners.|

[Back to Top](#dis-receive-component)

---

### OnStopFreezePDUProcessed

```c#
public UnityEvent<StopFreezePdu> OnStopFreezePDUProcessed
```

Called after a Stop/Freeze PDU is processed.

|Parameter|Description|
|---|---|
|StopFreezePDU|The Stop Freeze PDU to be passed to the listeners.|

[Back to Top](#dis-receive-component)

---

### ApplyToOwnerIfActivated

```c#
void ApplyToOwnerIfActivated
(
  EntityStatePdu StatePDU
)
```

Applies the location and rotation to the given Entity State PDU to the owning actor

|Parameter|Description|
|---|---|
|StatePDU|The Entity State PDU that contains the location and rotation to apply to the owning actor.|

[Back to Top](#dis-receive-component)

---

### DelayedDestroy

```c#
IEnumerator DelayedDestroy
(
  float timeToDelay
)
```

Responsible for destroying a DIS entity that times out.

|Parameter|Description|
|---|---|
|timeToDelay|The amount of time to delay destroying the game object for.|

|Returns|
|---|
|The yield instruction to return to the coroutine awaiting this function.|

[Back to Top](#dis-receive-component)

---

### DoDeadReckoning

```c#
public void DoDeadReckoning
(
  float DeltaTime
)
```

Calculates the dead reckoned PDU with given time DeltaTime.

|Parameter|Description|
|---|---|
|DeltaTime|The time since the last tick|

[Back to Top](#dis-receive-component)

---

### GroundClamping

```c#
public virtual void GroundClamping()
```

Clamps an entity to the ground. Should call OnGroundClampingUpdate event when finished.

[Back to Top](#dis-receive-component)

---

### Lerp

```c#
double Lerp(double a, double b, float t)
```

Returns a value that is a percentage of the way between two given values.

|Parameter|Description|
|---|---|
|a|Start value. Will be returned if t = 0.|
|b|End value. Will be returned if t = 1.|
|t|Value used to interpolate between a and b.|

|Returns|
|---|
|The lerped value.|

[Back to Top](#dis-receive-component)

---

### HandleDesignatorPDU

```c#
public void HandleDesignatorPDU
(
  DesignatorPdu NewDesignatorPDU
)
```

Handles receipt of a new designator PDU.

|Parameter|Description|
|---|---|
|NewDesignatorPDU|The designator PDU being handled|

[Back to Top](#dis-receive-component)

---

### HandleDetonationPDU

```c#
public void HandleDetonationPDU
(
  DetonationPdu NewDetonationPDU
)
```

Handles receipt of a new detonation PDU.

|Parameter|Description|
|---|---|
|NewDetonationPDU|The detonation PDU being handled|

[Back to Top](#dis-receive-component)

---

### HandleDISHeartbeat

```c#
void HandleDISHeartbeat()
```

Handles the coroutine responsible for timing out a DIS entity.

[Back to Top](#dis-receive-component)

---

### HandleElectronicEmissionsPDU

```c#
public void HandleElectronicEmissionsPDU
(
  ElectronicEmissionsPdu NewElectronicEmissionsPDU
)
```

Handles receipt of a new electronic emissions PDU.

|Parameter|Description|
|---|---|
|NewElectronicEmissionsPDU|The electronic emissions PDU being handled|

[Back to Top](#dis-receive-component)

---

### HandleEntityStatePDU

```c#
public void HandleEntityStatePDU
(
  EntityStatePdu NewEntityStatePDU
)
```

Handles receipt of a new entity state PDU.

|Parameter|Description|
|---|---|
|NewEntityStatePDU|The entity state PDU being handled|

[Back to Top](#dis-receive-component)

---

### HandleEntityStateUpdatePDU

```c#
public void HandleEntityStateUpdatePDU
(
  EntityStateUpdatePdu NewEntityStateUpdatePDU
)
```

Handles receipt of a new entity state update PDU.

|Parameter|Description|
|---|---|
|NewEntityStateUpdatePDU|The entity state update PDU being handled|

[Back to Top](#dis-receive-component)

---

### HandleFirePDU

```c#
public void HandleFirePDU
(
  FirePdu NewFirePDU
)
```

Handles receipt of a new fire PDU.

|Parameter|Description|
|---|---|
|NewFirePDU|The fire PDU being handled|

[Back to Top](#dis-receive-component)

---

### HandleRemoveEntityPDU

```c#
public void HandleRemoveEntityPDU
(
  RemoveEntityPdu NewRemoveEntityPDU
)
```

Handles receipt of a new remove entity PDU.

|Parameter|Description|
|---|---|
|NewRemoveEntityPDU|The remove entity PDU being handled|

[Back to Top](#dis-receive-component)

---

### HandleSignalPDU

```c#
public void HandleSignalPDU
(
  SignalPdu NewSignalPDUIn
)
```

Handles receipt of a new Signal PDUs.

|Parameter|Description|
|---|---|
|NewSignalPDUIn|The Signal PDU being handled|

[Back to Top](#dis-receive-component)

---

### HandleStartResumePDU

```c#
public void HandleStartResumePDU
(
  StartResumePdu NewStartResumePDU
)
```

Handles receipt of a new start resume PDU.

|Parameter|Description|
|---|---|
|NewStartResumePDU|The start/resume PDU being handled|

[Back to Top](#dis-receive-component)

---

### HandleStopFreezePDU

```c#
public void HandleStopFreezePDU
(
  StopFreezePdu NewStopFreezePDU
)
```

Handles receipt of a new stop freeze PDU.

|Parameter|Description|
|---|---|
|NewStopFreezePDU|The stop/freeze PDU being handled|

[Back to Top](#dis-receive-component)

---

### MapRangeClamped

```c#
float MapRangeClamped
(
  float Value,
  float InRangeA,
  float InRangeB,
  float OutRangeA,
  float OutRangeB
)
```

Maps a given value between two numbers and clamps it to a given range.

|Parameter|Description|
|---|---|
|Value|The value to map and clamp.|
|InRangeA|Minimum value of the input value range.|
|InRangeB|Maximum value of the input value range.|
|OutRangeA|Minimum value of the output value range.|
|OutRangeB|Maximum value of the output value range.|

|Returns|
|---|
|The value that has been mapped and clamped.|

[Back to Top](#dis-receive-component)

---

### OnDestroy

```c#
private void OnDestroy()
```

This function is called when the MonoBehaviour will be destroyed.

[Back to Top](#dis-receive-component)

---

### SmoothDeadReckoning

```c#
EntityStatePdu SmoothDeadReckoning
(
  EntityStatePdu DeadReckonPDUToSmooth
)
```

Smooths the dead reckoned PDUs over a set time frame.

|Parameter|Description|
|---|---|
|DeadReckonPDUToSmooth|The dead reckoning pdu to use for this smoothing|

|Returns|
|A new entity state PDU to use with smoothed values|

[Back to Top](#dis-receive-component)

---

### Start

```c#
private void Start()
```

Start is called on the frame when a script is enabled just before any of the Update methods are called the first time.

<https://docs.unity3d.com/ScriptReference/MonoBehaviour.Start.html>

[Back to Top](#dis-receive-component)

---

### Update

```c#
void Update()
```

Update is called every frame, if the MonoBehaviour is enabled.

<https://docs.unity3d.com/ScriptReference/MonoBehaviour.Update.html>

[Back to Top](#dis-receive-component)

---

### UpdateCommonEntityStateInfo

```c#
void UpdateCommonEntityStateInfo
(
  EntityStatePdu NewEntityStatePDU
)
```

Updates information from an entity state PDU to this actor.

|Parameter|Description|
|---|---|
|NewEntityStatePDU|The entity state PDU being handled|

[Back to Top](#dis-receive-component)

---
