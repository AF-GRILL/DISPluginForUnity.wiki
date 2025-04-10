# Dead Reckoning Library

Dead Reckoning Blueprint Function Library. Houses functions for performing dead reckoning.

```c#
public class DeadReckoningLibrary
```

## Includes

* [GlmSharp](https://github.com/Philip-Trettner/GlmSharp)
* [OpenDis.Dis1998](https://github.com/open-dis/open-dis-csharp/tree/master/CsharpDis6/OpenDis/Dis1998)
* [System](https://learn.microsoft.com/en-us/dotnet/api/system?view=net-8.0)
* [UnityEngine](https://docs.unity3d.com/ScriptReference/)

[Back to Top](#dead-reckoning-library)

---

## Members

|Access||Type|Name|Description|
|---|---|---:|---|---|
|Private|Static Const|double|[ALLOWABLE_FLOATING_POINT_ERROR](#allowable_floating_point_error)|The minimum offset a floating point number can have to be approximately equal.|
|Private|Static Const|double|[MIN_ROTATION_RATE](#min_rotation_rate)|Minimum significant rotation rate = 1deg/5sec.|

[Back to Top](#dead-reckoning-library)

---

## Functions

|Access||Return|Name|Description|
|---|---|---:|---|---|
|Public|Static|[Orientation](https://github.com/open-dis/open-dis-csharp/blob/master/CsharpDis6/OpenDis/Dis1998/Generated/Orientation.cs)|[CalculateBodyDeadReckonedPosition](#calculatebodydeadreckonedposition)([dvec3](https://github.com/Philip-Trettner/GlmSharp/blob/master/GlmSharp/GlmSharp/Vec3/dvec3.cs) entityLocation, [dvec3](https://github.com/Philip-Trettner/GlmSharp/blob/master/GlmSharp/GlmSharp/Vec3/dvec3.cs) entityLinearVelocity, [dvec3](https://github.com/Philip-Trettner/GlmSharp/blob/master/GlmSharp/GlmSharp/Vec3/dvec3.cs) entityLinearAcceleration, [dvec3](https://github.com/Philip-Trettner/GlmSharp/blob/master/GlmSharp/GlmSharp/Vec3/dvec3.cs) entityAngularVelocity, [Orientation](https://github.com/open-dis/open-dis-csharp/blob/master/CsharpDis6/OpenDis/Dis1998/Generated/Orientation.cs) entityOrientation, float deltaTime, bool includeAcceleration)|Calculates the new position vector using the given velocity, acceleration, and time increment given in body coordinates|
|Public|Static|[Orientation](https://github.com/open-dis/open-dis-csharp/blob/master/CsharpDis6/OpenDis/Dis1998/Generated/Orientation.cs)|[CalculateDeadReckonedOrientation](#calculatedeadreckonedorientation)([Orientation](https://github.com/open-dis/open-dis-csharp/blob/master/CsharpDis6/OpenDis/Dis1998/Generated/Orientation.cs) entityOrientation, [dvec3](https://github.com/Philip-Trettner/GlmSharp/blob/master/GlmSharp/GlmSharp/Vec3/dvec3.cs) entityAngularVelocity, float deltaTime)|Calculates the new orientation vector using the given velocity, acceleration, and time increment|
|Public|Static|[dvec3](https://github.com/Philip-Trettner/GlmSharp/blob/master/GlmSharp/GlmSharp/Vec3/dvec3.cs)|[CalculateDeadReckonedPosition](#calculatedeadreckonedposition)([dvec3](https://github.com/Philip-Trettner/GlmSharp/blob/master/GlmSharp/GlmSharp/Vec3/dvec3.cs) PositionVector, [dvec3](https://github.com/Philip-Trettner/GlmSharp/blob/master/GlmSharp/GlmSharp/Vec3/dvec3.cs) VelocityVector, [dvec3](https://github.com/Philip-Trettner/GlmSharp/blob/master/GlmSharp/GlmSharp/Vec3/dvec3.cs) AccelerationVector, float DeltaTime)|Calculates the new position vector using the given velocity, acceleration, and time increment|
|Public|Static|[Orientation](https://github.com/open-dis/open-dis-csharp/blob/master/CsharpDis6/OpenDis/Dis1998/Generated/Orientation.cs)|[CalculateOrientationFromQuaternion](#calculateorientationfromquaternion)([dvec3](https://github.com/Philip-Trettner/GlmSharp/blob/master/GlmSharp/GlmSharp/Vec3/dvec3.cs) AngularVelocity, [Quaternion](https://docs.unity3d.com/ScriptReference/Quaternion.html) localQuaternion, float deltaTime)|Converts a Quaternion into an OpenDIS Orientation (Psi, Theta, Phi).|
|Public|Static|[dmat3](https://github.com/Philip-Trettner/GlmSharp/blob/master/GlmSharp/GlmSharp/Mat3x3/dmat3.cs)|[CreateDeadReckoningMatrix](#createdeadreckoningmatrix)([dvec3](https://github.com/Philip-Trettner/GlmSharp/blob/master/GlmSharp/GlmSharp/Vec3/dvec3.cs) AngularVelocityVector, double DeltaTime)|Calculates and returns the dead reckoning matrix used for calculating entity rotation|
|Public|Static|[Quaternion](https://docs.unity3d.com/ScriptReference/Quaternion.html)|[CreateDeadReckoningQuaternion](#createdeadreckoningquaternion)([dvec3](https://github.com/Philip-Trettner/GlmSharp/blob/master/GlmSharp/GlmSharp/Vec3/dvec3.cs) AngularVelocityVector, double DeltaTime)|Calculates and returns the dead reckoning quaternion used for calculating entity rotation|
|Public|Static|bool|[DeadReckoning](#deadreckoning)([EntityStatePdu](https://github.com/open-dis/open-dis-csharp/blob/master/CsharpDis6/OpenDis/Dis1998/Generated/EntityStatePdu.cs) EntityPduToDeadReckon, float DeltaTime, ref [EntityStatePdu](https://github.com/open-dis/open-dis-csharp/blob/master/CsharpDis6/OpenDis/Dis1998/Generated/EntityStatePdu.cs) DeadReckonedPdu)|Performs dead reckoning on the given Entity PDU|
|Public|Static|byte[]|[FormOtherParameters](#formotherparameters)([EDeadReckoningAlgorithm](../Enums/DeadReckoningAlgorithm) DeadReckoningAlgorithm, [Orientation](https://github.com/open-dis/open-dis-csharp/blob/master/CsharpDis6/OpenDis/Dis1998/Generated/Orientation.cs) EntityPsiThetaPhiRadians, [Vector3Double](https://github.com/open-dis/open-dis-csharp/blob/master/CsharpDis6/OpenDis/Dis1998/Generated/Vector3Double.cs) EntityECEFLocation)|Forms the Other Parameters section utilized in Dead Reckoning Parameters|
|Public|Static|[dmat3](https://github.com/Philip-Trettner/GlmSharp/blob/master/GlmSharp/GlmSharp/Mat3x3/dmat3.cs)|[GetEntityOrientationMatrix](#getentityorientationmatrix)([Orientation](https://github.com/open-dis/open-dis-csharp/blob/master/CsharpDis6/OpenDis/Dis1998/Generated/Orientation.cs) entityOrientation)|Calculates a DIS entity's orientation matrix from the provided Euler angles|
|Public|Static|[Quaternion](https://docs.unity3d.com/ScriptReference/Quaternion.html)|[GetEntityOrientationQuaternion](#getentityorientationquaternion)(double PsiRadians, double ThetaRadians, double PhiRadians)|Calculates a DIS entity's orientation quaternion from the provided Euler angles|
|Public|Static|bool|[GetLocalEulerAngles](#getlocaleulerangles)(byte[] otherParameters, out [Orientation](https://github.com/open-dis/open-dis-csharp/blob/master/CsharpDis6/OpenDis/Dis1998/Generated/Orientation.cs) localRotation)|Gets the local yaw, pitch, and roll from the other parameters structure. The yaw, pitch, and roll act on the entity's local North, East, Down vectors|
|Public|Static|bool|[GetLocalQuaternionAngles](#getlocalquaternionangles)(byte[] otherParameters, out [Quaternion](https://docs.unity3d.com/ScriptReference/Quaternion.html) localRotation)|Gets the local entity orientation as a quaternion from the dead reckoning other parameters|

[Back to Top](#dead-reckoning-library)

---

## Details

### ALLOWABLE_FLOATING_POINT_ERROR

```c#
private static readonly double ALLOWABLE_FLOATING_POINT_ERROR = 1e-7
```

The minimum offset a floating point number can have to be approximately equal.

[Back to Top](#dead-reckoning-library)

---

### MIN_ROTATION_RATE

```c#
private static readonly double MIN_ROTATION_RATE = 0.2 * Math.PI / 180
```

Minimum significant rotation rate = 1deg/5sec.

[Back to Top](#dead-reckoning-library)

---

### CalculateBodyDeadReckonedPosition

```c#
public static dvec3 CalculateBodyDeadReckonedPosition
(
    dvec3 entityLocation,
    dvec3 entityLinearVelocity,
    dvec3 entityLinearAcceleration,
    dvec3 entityAngularVelocity,
    Orientation entityOrientation,
    float deltaTime,
    bool includeAcceleration
)
```

Calculates the new position vector using the given velocity, acceleration, and time increment given in body coordinates.

|Parameter|Description|
|---|---|
|entityLocation|The initial position of the entity in body coordinates.|
|entityLinearVelocity|The initial velocity in body coordinates.|
|entityLinearAcceleration|The initial linear acceleration in body coordinates.|
|entityAngularVelocity|The initial angular acceleration in body coordinates.|
|entityOrientation|The orientation of the entity in radians.|
|deltaTime|The time increment for dead reckoning calculation.|
|includeAcceleration|Whether or not acceleration should be included in the body position calculation. Acceleration is typically not used for FPB and RPB dead reckoning formulas.|

|Returns|
|---|
|The position vector in body coordinates.|

[Back to Top](#dead-reckoning-library)

---

### CalculateDeadReckonedOrientation

```c#
public static Orientation CalculateDeadReckonedOrientation
(
    Orientation entityOrientation,
    dvec3 entityAngularVelocity,
    float deltaTime
)
```

Calculates the new orientation vector using the given velocity, acceleration, and time increment.

|Parameter|Description|
|---|---|
|entityOrientation|The rotation about the Z axis in radians|
|entityAngularVelocity|The rotation about the Y axis in radians|
|deltaTime|The rotation about the X axis in radians|

|Returns|
|---|
|The dead reckoning orientation matrix based off the given Entity Orientation and Entity Angular Velocity.|

[Back to Top](#dead-reckoning-library)

---

### CalculateDeadReckonedPosition

```c#
public static dvec3 CalculateDeadReckonedPosition
(
    dvec3 entityLocation,
    dvec3 entityLinearVelocity,
    dvec3 entityAcceleration,
    float deltaTime
)
```

Calculates the new position vector using the given velocity, acceleration, and time increment.

|Parameter|Description|
|---|---|
|entityLocation|The initial position of the entity in world coordinates|
|entityLinearVelocity|The initial velocity in world coordinates|
|entityAcceleration|The initial acceleration in world coordinates|
|deltaTime|The time increment for dead reckoning calculation|

|Returns|
|---|
|The calulated dead reckoned position.|

[Back to Top](#dead-reckoning-library)

---

### CalculateOrientationFromQuaternion

```c#
public static Orientation CalculateOrientationFromQuaternion
(
    dvec3 AngularVelocity,
    Quaternion localQuaternion,
    float deltaTime
)
```

Calculates the new position vector using the given velocity, acceleration, and time increment.

|Parameter|Description|
|---|---|
|AngularVelocity|The Entity PDU being dead reckoned.|
|localQuaternion|The Quaternion to convert into an Orientation (Psi, Theta, Phi).|
|deltaTime|The time increment for dead reckoning calculation.|

|Returns|
|---|
|The OpenDIS Orientation.|

[Back to Top](#dead-reckoning-library)

---

### CreateDeadReckoningMatrix

```c#
public static dmat3 CreateDeadReckoningMatrix
(
    dvec3 entityAngularVelocity,
    float deltaTime
)
```

Calculates and returns the dead reckoning matrix used for calculating entity rotation

|Parameter|Description|
|---|---|
|entityAngularVelocity|The angular velocity vector in body coordinates|
|DeltaTime|The time increment for dead reckoning calculations|

|Returns|
|---|
|The dead reckoning matrix based off the given Entity Angular Velocity|

[Back to Top](#dead-reckoning-library)

---

### CreateDeadReckoningQuaternion

```c#
public static Quaternion CreateDeadReckoningQuaternion
(
    dvec3 AngularVelocityVector,
    double DeltaTime
)
```

Calculates and returns the dead reckoning quaternion used for calculating entity rotation.

|Parameter|Description|
|---|---|
|AngularVelocityVector|The angular velocity vector in body coordinates|
|DeltaTime|The time increment for dead reckoning calculations|

|Returns|
|---|
|The dead reckoning quaternion used for calculating entity rotation|

[Back to Top](#dead-reckoning-library)

---

### DeadReckoning

```c#
public static bool DeadReckoning
(
    EntityStatePdu EntityPduToDeadReckon,
    float DeltaTime,
    ref EntityStatePdu DeadReckonedPdu
)
```

Performs dead reckoning on the given Entity PDU.

|Parameter|Description|
|---|---|
|EntityPDUToDeadReckon|The Entity State PDU to perform dead reckoning on|
|DeltaTime|The time elapsed in seconds that dead reckoning should be calculated for|
|DeadReckonedPdu|The resulting dead reckoned EntityStatePDU that contains all of the dead reckoning information|

|Returns|
|---|
|True if dead reckoning algorithm is supported and dead reckoning was performed. False otherwise.|

[Back to Top](#dead-reckoning-library)

---

### FormOtherParameters

```c#
public static byte[] FormOtherParameters
(
    EDeadReckoningAlgorithm DeadReckoningAlgorithm,
    Orientation EntityPsiThetaPhiRadians,
    Vector3Double EntityECEFLocation
)
```

Forms the Other Parameters section utilized in Dead Reckoning Parameters.

|Parameter|Description|
|---|---|
|DeadReckoningAlgorithm|The dead reckoning algorithm being used|
|EntityPsiThetaPhiRadians|The Psi, Theta, Phi orientation of the entity|
|EntityECEFLocation|The ECEF location of the entity|

|Returns|
|---|
|An array of 15 bytes representing the `Other Parameters` of the Dead Reckoning PDU|

[Back to Top](#dead-reckoning-library)

---

### GetEntityOrientationMatrix

```c#
public static dmat3 GetEntityOrientationMatrix
(
    Orientation entityOrientation
)
```

Calculates a DIS entity's orientation matrix from the provided Euler angles.

|Parameter|Description|
|---|---|
|entityOrientation|The orientation of the entity in radians|

|Returns|
|---|
|Orientation matrix from the provided Euler angles of a DIS entity|

[Back to Top](#dead-reckoning-library)

---

### GetEntityOrientationQuaternion

```c#
public static Quaternion GetEntityOrientationQuaternion
(
    double PsiRadians,
    double ThetaRadians,
    double PhiRadians
)
```

Calculates a DIS entity's orientation quaternion from the provided Euler angles.

|Parameter|Description|
|---|---|
|PsiRadians|The rotation about the Z axis in radians|
|ThetaRadians|The rotation about the Y axis in radians|
|PhiRadians|The rotation about the X axis in radians|

|Returns|
|---|
|A DIS entity's orientation quaternion from the provided Euler angles|

[Back to Top](#dead-reckoning-library)

---

### GetLocalEulerAngles

```c#
public static bool GetLocalEulerAngles
(
    byte[] otherParameters,
    out Orientation localRotation
)
```

Gets the local yaw, pitch, and roll from the other parameters structure. The yaw, pitch, and roll act on the entity's local North, East, Down vectors.

|Parameter|Description|
|---|---|
|otherParameters|The 120 bits sent as part of the dead reckoning parameters marked as other parameters sent as an array of bytes|
|localRotation|The local yaw, pitch, and roll of the entity in radians. Yaw is the heading from true north, positive to the right. Pitch is the elevation angle above or below the local horizon, positive up. Roll is the bank angle from the local horizontal, positive tile to the right|

|Returns|
|---|
|False if `OtherDeadReckoningParameters` has a length less than 15 or the Dead Reckoning Parameter Type (`OtherDeadReckoningParameters[0]`) is not set to 1. True otherwise.|

[Back to Top](#dead-reckoning-library)

---

### GetLocalQuaternionAngles

```c#
public static bool GetLocalQuaternionAngles
(
    byte[] otherParameters,
    out Quaternion localRotation
)
```

Gets the local entity orientation as a quaternion from the dead reckoning other parameters.

|Parameter|Description|
|---|---|
|otherParameters|The 120 bits sent as part of the dead reckoning parameters marked as other parameters sent as an array of bytes|
|localRotation|The four-valued unit quaternion that represents the entity's orientation|

|Returns|
|---|
|False if `OtherDeadReckoningParameters` has a length less than 15 or the Dead Reckoning Parameter Type (`OtherDeadReckoningParameters[0]`) is not set to 2. True otherwise.|

[Back to Top](#dead-reckoning-library)

---
