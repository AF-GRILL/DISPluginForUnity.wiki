# DIS Send Component

The DISSendComponent handles basic sending DIS functionality.  
It should be attached to actors where sending DIS is desired.

By default the DISSendComponent offers automatic Entity State PDU sending  
for the associated DIS Entity. Maintains a list of appropriate  
DIS variables (such as Entity ID).  

```c#
public class DISSendComponent 
  : MonoBehaviour
```

## Includes

* [GlmSharp](https://github.com/Philip-Trettner/GlmSharp)
* [OpenDis.Dis1998](https://github.com/open-dis/open-dis-csharp/tree/master/CsharpDis6/OpenDis/Dis1998)
* [System](https://learn.microsoft.com/en-us/dotnet/api/system?view=net-8.0)
* [UnityEngine](https://docs.unity3d.com/ScriptReference/)

[Back to Top](#dis-send-component)

---

## Members

|Access||Type|Name|Description|
|---|---|---:|---|---|
|Public||ushort|[CurrentEntityID](#currententityid)|The Entity ID of the associated entity. Each Entity ID should be unique to an entity in the sim. The Site ID and Application ID will be retrieved from the DISGameManager|
|Public||[EntityTypeEditor](./EntityTypeEditor)|[CurrentEntityType](#currententitytype)|The Entity Type of the associated entity. Specifies the kind of entity, the country of design, the domain, the specific identification of the entity, and any extra information necessary for describing the entity.|
|Public||[EDeadReckoningAlgorithm](../Enums/DeadReckoningAlgorithm)|[DeadReckoningAlgorithm](#deadreckoningalgorithm)|The dead reckoning algorithm to use|
|Public||float|[DeadReckoningOrientationThresholdDegrees](#deadreckoningorientationthresholddegrees)|If the dead reckoning orientation deviates more than this value away from the actual orientation, a new Entity State PDU will be sent|
|Public||float|[DeadReckoningPositionThresholdMeters](#deadreckoningpositionthresholdmeters)|If the dead reckoning position deviates more than this value away from the actual position in any axis, a new Entity State PDU will be sent|
|Private||float|[DeltaTimeSinceLastCalculationUpdate](#deltatimesincelastcalculationupdate)|The time in seconds since the last linear velocity, linear acceleration, and angular velocity parameters were calculated.|
|Private||float|[DeltaTimeSinceLastPDU](#deltatimesincelastpdu)|The time in seconds since the last PDU was recieved for this entity|
|Public||[GameObject](https://docs.unity3d.com/ScriptReference/GameObject.html)|[DISGameManager](#disgamemanager)|A reference to the DIS game manager game object|
|Private||[DISGameManager](./DISGameManager)|[disGameManagerScript](#disgamemanagerscript)|A reference to the [DISGameManager](./DISGameManager) script|
|Public||float|[DISHeartbeatSeconds](#disheartbeatseconds)|How often an Entity State PDU should be sent out for this entity|
|Public||int|[EntityAppearance](#entityappearance)|Specifies the dynamic changes to the entities appearance attributes|
|Public||int|[EntityCapabilities](#entitycapabilities)|The DIS Capabilities that the entity should have|
|Public||[EForceID](../Enums/ForceID)|[EntityForceID](#entityforceid)|Specifies the team or side the DIS entity is on|
|Public||string|[EntityMarking](#entitymarking)|Designates a friendly name for the DIS entity|
|Public||[EEntityStateSendingMode](../Enums/EntityStateSendingMode)|[EntityStatePDUSendingMode](#entitystatepdusendingmode)|Dictates if none are sent, Entity State PDUs are sent, or Entity State Update PDUs are sent|
|Private||[GeoreferenceSystem](./GeoreferenceSystem)|[georeferenceScript](#georeferencescript)|A reference to the [GeoreferenceSystem](./GeoreferenceSystem) script.|
|Private||[Vector3](https://docs.unity3d.com/ScriptReference/Vector3.html)|[LastCalculatedAngularVelocity](#lastcalculatedangularvelocity)|The angluar velocity at the last calculation step|
|Private||[Vector3](https://docs.unity3d.com/ScriptReference/Vector3.html)|[LastCalculatedBodyLinearAcceleration](#lastcalculatedbodylinearacceleration)|The body linear acceleration at the last calculation step|
|Private||[Vector3](https://docs.unity3d.com/ScriptReference/Vector3.html)|[LastCalculatedBodyLinearVelocity](#lastcalculatedbodylinearvelocity)|The body linear velocity at the last calculation step|
|Private||[Vector3](https://docs.unity3d.com/ScriptReference/Vector3.html)|[LastCalculatedECEFLinearAcceleration](#lastcalculatedeceflinearacceleration)|The ECEF linear acceleration at the last calculation step|
|Private||[Vector3](https://docs.unity3d.com/ScriptReference/Vector3.html)|[LastCalculatedECEFLinearVelocity](#lastcalculatedeceflinearvelocity)|The ECEF linear velocity at the last calculation step|
|Private||[Vector3](https://docs.unity3d.com/ScriptReference/Vector3.html)|[LastCalculatedUnityLinearVelocity](#lastcalculatedunitylinearvelocity)|The Unity linear velocity at the last calculation step|
|Private||[Vector3](https://docs.unity3d.com/ScriptReference/Vector3.html)|[LastCalculatedUnityLocation](#lastcalculatedunitylocation)|The Unity location at the last calculation step|
|Private||[Quaternion](https://docs.unity3d.com/ScriptReference/Quaternion.html)|[LastCalculatedUnityRotation](#lastcalculatedunityrotation)|The Unity rotation at the last calculation step|
|Public||[EntityStatePdu](https://github.com/open-dis/open-dis-csharp/blob/master/CsharpDis6/OpenDis/Dis1998/Generated/EntityStatePdu.cs)|[MostRecentDeadReckoningPDU](#mostrecentdeadreckoningpdu)|The most recent Dead Reckoned Entity State PDU that has been calculated|
|Public||[EntityStatePdu](https://github.com/open-dis/open-dis-csharp/blob/master/CsharpDis6/OpenDis/Dis1998/Generated/EntityStatePdu.cs)|[MostRecentEntityStatePDU](#mostrecententitystatepdu)|The most recent Entity State PDU that has been received|
|Private||[PDUSender](./PDUSender)|[pduSenderScript](#pdusenderscript)|A reference to the [PDUSender](./PDUSender) script.|

[Back to Top](#dis-send-component)

---

## Functions

|Access||Return|Name|Description|
|---|---|---:|---|---|
|Public||[Vector3](https://docs.unity3d.com/ScriptReference/Vector3.html)|[CalculateAngularVelocity](#calculateangularvelocity)()|Calculates the Angular Velocity of the entity that this component is attached to|
|Public||void|[CalculateBodyLinearVelocityAndAcceleration](#calculatebodylinearvelocityandacceleration)([Vector3](https://docs.unity3d.com/ScriptReference/Vector3.html) AngularVelocity, out [Vector3](https://docs.unity3d.com/ScriptReference/Vector3.html) BodyLinearVelocity, out [Vector3](https://docs.unity3d.com/ScriptReference/Vector3.html) BodyLinearAcceleration)|Calculates the Linear Velocity and Linear Acceleration of the entity that this component is attached to|
|Public||void|[CalculateECEFLinearVelocityAndAcceleration](#calculateeceflinearvelocityandacceleration)(out [Vector3](https://docs.unity3d.com/ScriptReference/Vector3.html) ECEFLinearVelocity, out [Vector3](https://docs.unity3d.com/ScriptReference/Vector3.html) ECEFLinearAcceleration)|Calculates the Linear Velocity and Linear Acceleration of the entity that this component is attached to|
|Public||bool|[CheckDeadReckoningThresholds](#checkdeadreckoningthresholds)()|Compares the current Dead Reckoning location/orientation to the actual location/orientation of the entity|
|Public||bool|[CheckEcefPositionThreshold](#checkecefpositionthreshold)()|Checks whether or not the ECEF position threshold between the actual position and Dead Reckoning position has been exceeded.|
|Public||bool|[CheckOrientationMatrixThreshold](#checkorientationmatrixthreshold)()|Checks whether or not the orientation threshold between the actual orientation and Dead Reckoning orientation has been exceeded|
|Public||bool|[CheckOrientationQuaternionThreshold](#checkorientationquaternionthreshold)()|Checks whether or not the orientation threshold between the actual orientation and Dead Reckoning orientation has been exceeded|
|Protected||bool|[EmitAppropriatePDU](#emitappropriatepdu)([EntityStatePdu](https://github.com/open-dis/open-dis-csharp/blob/master/CsharpDis6/OpenDis/Dis1998/Generated/EntityStatePdu.cs) pduToSend)|Takes in an Entity State PDU and emits it as an Entity State or Entity State Update PDU|
|Public||[EntityStatePdu](https://github.com/open-dis/open-dis-csharp/blob/master/CsharpDis6/OpenDis/Dis1998/Generated/EntityStatePdu.cs)|[FormEntityStatePDU](#formentitystatepdu)()|Forms an Entity State PDU based on current known information about the Entity|
|Private||void|[OnDestroy](#ondestroy)()|This function is called when the MonoBehaviour will be destroyed.|
|Public||bool|[SendEntityStatePDU](#sendentitystatepdu)()|Attempts to send an updated Entity State or Entity State Update PDU|
|Public||void|[SetDeadReckoningAlgorithm](#setdeadreckoningalgorithm)([EDeadReckoningAlgorithm](../Enums/DeadReckoningAlgorithm) NewDeadReckoningAlgorithm)|Updates the Dead Reckoning algorithm being used by the Send Component|
|Public||void|[SetEntityAppearance](#setentityappearance)(int NewEntityAppearance)|Updates the appearance of the entity|
|Public||void|[SetEntityCapabilities](#setentitycapabilities)(int NewEntityCapabilities)|Updates the Capabilities that the entity has|
|Private||void|[Start](#start)()|Start is called on the frame when a script is enabled just before any of the Update methods are called the first time.|
|Private||void|[Update](#update)()|Update is called every frame, if the MonoBehaviour is enabled.|
|Protected||void|[UpdateEntityStateCalculations](#updateentitystatecalculations)()|Updates last calculated linear velocity, linear acceleration, and angular velocity|

[Back to Top](#dis-send-component)

---

## Details

### CurrentEntityID

```c#
public ushort EntityID
```

The Entity ID of the associated entity. Each Entity ID should be unique to an entity in the sim. The Site ID and Application ID will be retrieved from the DISGameManager

[Back to Top](#dis-send-component)

---

### CurrentEntityType

```c#
public EntityIDEditor EntityType
```

The Entity Type of the associated entity. Specifies the kind of entity, the country of design, the domain, the specific identification of the entity, and any extra information necessary for describing the entity.

[Back to Top](#dis-send-component)

---

### DeadReckoningAlgorithm

```c#
public EDeadReckoningAlgorithm DeadReckoningAlgorithm = EDeadReckoningAlgorithm.Static
```

The dead reckoning algorithm to use.

[Back to Top](#dis-send-component)

---

### DeadReckoningOrientationThresholdDegrees

```c#
public float DeadReckoningOrientationThresholdDegrees = 3
```

The orientation threshold to use for dead reckoning. If the dead reckoning orientation deviates more than this value away from the actual orientation, a new Entity State PDU will be sent.  
This value should be in degrees.

Minimum Value: `0`

[Back to Top](#dis-send-component)

---

### DeadReckoningPositionThresholdMeters

```c#
public float DeadReckoningPositionThresholdMeters = 1
```

The position threshold to use for dead reckoning. If the dead reckoning position deviates more than this value away from the actual position in any axis, a new Entity State PDU will be sent.  
This value should be in meters.

Minimum Value: `0`

[Back to Top](#dis-send-component)

---

### DeltaTimeSinceLastCalculationUpdate

```c#
private float DeltaTimeSinceLastCalculationUpdate
```

The time in seconds since the last linear velocity, linear acceleration, and angular velocity parameters were calculated.

[Back to Top](#dis-send-component)

---

### DeltaTimeSinceLastPDU

```c#
private float DeltaTimeSinceLastPDU = 0
```

The time in seconds since the last PDU was recieved for this entity.

[Back to Top](#dis-send-component)

---

### DISGameManager

```c#
public GameObject DISGameManager
```

A reference to the DIS game manager.

[Back to Top](#dis-send-component)

---

### DISGameManagerScript

```c#
private Coroutine DISHeartbeatCoroutine
```

A reference to the [DISGameManager](./DISGameManager) script

[Back to Top](#dis-send-component)

---

### DISHeartbeatSeconds

```c#
public float DISHeartbeatSeconds = 5.0f
```

How often an Entity State PDU should be sent out for this entity.  
Timer gets reset if an Entity State PDU gets sent out by this component by another means (ex: threshold clipping).

Minimum Value: `0`

[Back to Top](#dis-send-component)

---

### EntityAppearance

```c#
public int EntityAppearance = 0
```

Specifies the dynamic changes to the entities appearance attributes.

Minimum Value: `0`

[Back to Top](#dis-send-component)

---

### EntityCapabilities

```c#
public int EntityCapabilities = 0
```

The DIS Capabilities that the entity should have. Int representation of a collection of boolean fields which describe the capabilities of the entity.

Minimum Value: `0`

[Back to Top](#dis-send-component)

---

### EntityForceID

```c#
public EForceID EntityForceID
```

The Force ID of the associated entity. Specifies the team or side the DIS entity is on.

[Back to Top](#dis-send-component)

---

### EntityMarking

```c#
public string EntityMarking
```

The Entity Marking of the associated entity. Designates a friendly name for the DIS entity.  
Max of 11 characters should be used. If more than 11 are used, it will be truncated.

[Back to Top](#dis-send-component)

---

### EntityStatePDUSendingMode

```c#
public EEntityStateSendingMode EntityStatePDUSendingMode = EEntityStateSendingMode.None
```

The sending mode that this entity should use for Entity State PDUs.  
Dictates if none are sent, Entity State PDUs are sent, or Entity State Update PDUs are sent.  
Distribution of Entity State PDUs are handled internally by the DIS Component via the overridable "SendEntityStatePDU" function.

[Back to Top](#dis-send-component)

---

### GeoreferenceScript

```c#
public GeoreferenceSystem georeferenceScript
```

A reference to the [GeoreferenceSystem](./GeoreferenceSystem) script.

[Back to Top](#dis-send-component)

---

### LastCalculatedAngularVelocity

```c#
private Vector3 LastCalculatedAngularVelocity
```

The angluar velocity at the last calculation step.

[Back to Top](#dis-send-component)

---

### LastCalculatedBodyLinearAcceleration

```c#
private Vector3 LastCalculatedBodyLinearAcceleration
```

The body linear acceleration at the last calculation step.

[Back to Top](#dis-send-component)

---

### LastCalculatedBodyLinearVelocity

```c#
private Vector3 LastCalculatedBodyLinearVelocity
```

The body linear velocity at the last calculation step.

[Back to Top](#dis-send-component)

---

### LastCalculatedECEFLinearAcceleration

```c#
private Vector3 LastCalculatedECEFLinearAcceleration
```

The ECEF linear acceleration at the last calculation step.

[Back to Top](#dis-send-component)

---

### LastCalculatedECEFLinearVelocity

```c#
private Vector3 LastCalculatedECEFLinearVelocity
```

The ECEF linear velocity at the last calculation step.

[Back to Top](#dis-send-component)

---

### LastCalculatedUnityLinearVelocity

```c#
private Vector3 LastCalculatedUnityLinearVelocity
```

The Unity linear velocity at the last calculation step.

[Back to Top](#dis-send-component)

---

### LastCalculatedUnityLocation

```c#
private Vector3 LastCalculatedUnityLocation
```

The Unity location at the last calculation step.

[Back to Top](#dis-send-component)

---

### LastCalculatedUnityRotation

```c#
private FRotator LastCalculatedUnityRotation
```

The Unity rotation at the last calculation step.

[Back to Top](#dis-send-component)

---

### MostRecentDeadReckoningPDU

```c#
public EntityStatePdu MostRecentDeadReckoningPDU
```

The most recent Dead Reckoned Entity State PDU that has been calculated.

[Back to Top](#dis-send-component)

---

### MostRecentEntityStatePDU

```c#
public EntityStatePdu MostRecentEntityStatePDU
```

The most recent Entity State PDU that has been received.

[Back to Top](#dis-send-component)

---

### PDUSenderScript

```c#

```

A reference to the [PDUSender](./PDUSender) script.

[Back to Top](#dis-send-component)

---

### CalculateAngularVelocity

```c#
public Vector3 CalculateAngularVelocity()
```

Calculates the Angular Velocity of the entity that this component is attached to.  
Returns an Vector3 containing the angular velocity in radians per second.

[Back to Top](#dis-send-component)

---

### CalculateBodyLinearVelocityAndAcceleration

```c#
public void CalculateBodyLinearVelocityAndAcceleration
(
  Vector3 AngularVelocity,
  out Vector3 BodyLinearVelocity,
  out Vector3 BodyLinearAcceleration
)
```

Calculates the Linear Velocity and Linear Acceleration of the entity that this component is attached to. Calculates them in terms of entity body coordinates.

|Parameter|Description|
|---|---|
|AngularVelocity|The current angular velocity of the entity|
|BodyLinearVelocity|The linear velocity of the entity in Body coordinates|
|BodyLinearAcceleration|The linear acceleration of the entity in Body coordinates|

[Back to Top](#dis-send-component)

---

### CalculateECEFLinearVelocityAndAcceleration

```c#
public void CalculateECEFLinearVelocityAndAcceleration
(
  out Vector3 ECEFLinearVelocity,
  out Vector3 ECEFLinearAcceleration
)
```

Calculates the Linear Velocity and Linear Acceleration of the entity that this component is attached to. Calculates them in terms of ECEF coordinates.

|Parameter|Description|
|---|---|
|ECEFLinearVelocity|The linear velocity of the entity in ECEF coordinates|
|ECEFLinearAcceleration|The linear acceleration of the entity in ECEF coordinates|

[Back to Top](#dis-send-component)

---

### CheckDeadReckoningThresholds

```c#
public bool CheckDeadReckoningThresholds()
```

Compares the current Dead Reckoning location/orientation to the actual location/orientation of the entity.

|Returns|
|---|
|True if the comparison is outside of the Dead Reckoning threshold|

[Back to Top](#dis-send-component)

---

### CheckEcefPositionThreshold

```c#
public bool CheckEcefPositionThreshold()
```

Checks whether or not the ECEF position threshold between the actual position and Dead Reckoning position has been exceeded.

|Returns|
|---|
|True if the comparison is outside of the position threshold|

[Back to Top](#dis-send-component)

---

### CheckOrientationMatrixThreshold

```c#
public bool CheckOrientationMatrixThreshold()
```

Checks whether or not the orientation threshold between the actual orientation and Dead Reckoning orientation has been exceeded. Utilizes matrices to calculate it.

|Returns|
|---|
|True if the comparison is outside of the orientation threshold|

[Back to Top](#dis-send-component)

---

### CheckOrientationQuaternionThreshold

```c#
public bool CheckOrientationQuaternionThreshold()
```

Checks whether or not the orientation threshold between the actual orientation and Dead Reckoning orientation has been exceeded. Utilizes quaternions to calculate it.

|Returns|
|---|
|True if the comparison is outside of the orientation threshold|

[Back to Top](#dis-send-component)

---

### EmitAppropriatePDU

```c#
bool EmitAppropriatePDU
(
  EntityStatePdu pduToSend
)
```

Takes in an Entity State PDU and emits it as an Entity State or Entity State Update PDU. Decides based on what EntityStatePDUSendingMode is set to.

|Parameter|Description|
|---|---|
|pduToSend|The Entity State PDU to emit|

|Returns|
|---|
|True if packets were sent correctly|

[Back to Top](#dis-send-component)

---

### FormEntityStatePDU

```c#
public EntityStatePdu FormEntityStatePDU()
```

Forms an Entity State PDU based on current known information about the Entity.

|Returns|
|---|
|The Entity State PDU that was formed|

[Back to Top](#dis-send-component)

---

### OnDestroy

```c#
private void OnDestroy()
```

This function is called when the MonoBehaviour will be destroyed.

<https://docs.unity3d.com/ScriptReference/MonoBehaviour.OnDestroy.html>

[Back to Top](#dis-send-component)

---

### SendEntityStatePDU

```c#
public bool SendEntityStatePDU()
```

Attempts to send an updated Entity State or Entity State Update PDU. Checks Dead Reckoning threshold prior to sending.

|Returns|
|---|
|True if an entity state PDU or entity state update PDU was sent|

[Back to Top](#dis-send-component)

---

### SetDeadReckoningAlgorithm

```c#
public void SetDeadReckoningAlgorithm
(
  EDeadReckoningAlgorithm NewDeadReckoningAlgorithm
)
```

Updates the Dead Reckoning algorithm being used by the Send Component.

|Parameter|Description|
|---|---|
|NewDeadReckoningAlgorithm|The new dead reckoning algorithm to use|

[Back to Top](#dis-send-component)

---

### SetEntityAppearance

```c#
public void SetEntityAppearance
(
  int NewEntityAppearance
)
```

Updates the appearance of the entity.

|Parameter|Description|
|---|---|
|NewEntityAppearance|The new appearance that the entity has|

[Back to Top](#dis-send-component)

---

### SetEntityCapabilities

```c#
public void SetEntityCapabilities
(
  int NewEntityCapabilities
)
```

Updates the Capabilities that the entity has.

|Parameter|Description|
|---|---|
|NewEntityCapabilities|The new DIS capabilities that the entity has|

[Back to Top](#dis-send-component)

---

### Start

```c#
private void Start()
```

Start is called on the frame when a script is enabled just before any of the Update methods are called the first time.

<https://docs.unity3d.com/ScriptReference/MonoBehaviour.Start.html>

[Back to Top](#dis-send-component)

---

### Update

```c#
void Update()
```

Update is called every frame, if the MonoBehaviour is enabled.

<https://docs.unity3d.com/ScriptReference/MonoBehaviour.Update.html>

[Back to Top](#dis-send-component)

---

### UpdateEntityStateCalculations

```c#
void UpdateEntityStateCalculations()
```

Updates last calculated linear velocity, linear acceleration, and angular velocity.

[Back to Top](#dis-send-component)

---
