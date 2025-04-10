# Georeference System

The Georeference System handles conversions between Unity coordinates and geospatial coordinates.

```c#
public class GeoreferenceSystem 
  : MonoBehaviour
```

## Includes

* [GlmSharp](https://github.com/Philip-Trettner/GlmSharp)
* [OpenDis.Dis1998](https://github.com/open-dis/open-dis-csharp/tree/master/CsharpDis6/OpenDis/Dis1998)
* [System](https://learn.microsoft.com/en-us/dotnet/api/system?view=net-8.0)
* [UnityEngine](https://docs.unity3d.com/ScriptReference/)

[Back to Top](#georeference-system)

---

## Members

|Access||Type|Name|Description|
|---|---|---:|---|---|
||const|double|[EARTH_FLATTENING](#earth_flattening)|The WGS-84 inverse flattening value of the Earth.|
||const|double|[EARTH_MAJOR_AXIS](#earth_major_axis)|The WGS-84 equatorial radius of the Earth in meters.|
||const|double|[EARTH_MINOR_AXIS](#earth_minor_axis)|The WGS-84 polar radius of the Earth in meters.|
|Public||[EEarthShape](../Enums/EarthShape)|[EarthShape](#earthshape)|The shape of the world in the scene.|
|Private||[dmat4](https://github.com/Philip-Trettner/GlmSharp/blob/master/GlmSharp/GlmSharp/Mat4x4/dmat4.cs)|[ECEFFrameToWorldFrame](#ecefframetoworldframe)|The matrix to transform a vector from ECEF CRS to Unity.|
||const|double|[EPSILON](#epsilon)|Machine Epsilon - float approx 1e-7, double approx 2e-16|
|Private||[Vector3Double](https://github.com/open-dis/open-dis-csharp/blob/master/CsharpDis6/OpenDis/Dis1998/Generated/Vector3Double.cs)|[GeographicEllipsoid](#geographicellipsoid)|Vector containing ellipsoidal information pertaining to the WGS-84 Earth (X = [EARTH_MAJOR_AXIS](#earth_major_axis), Y = [EARTH_MAJOR_AXIS](#earth_major_axis), Z = [EARTH_MINOR_AXIS](#earth_minor_axis)).|
|Private||[Vector3Double](https://github.com/open-dis/open-dis-csharp/blob/master/CsharpDis6/OpenDis/Dis1998/Generated/Vector3Double.cs)|[OriginECEF](#originecef)|The ECEF location of the Unity origin.|
|Public||[FLatLonAlt](../Structs/LatLonAlt)|[OriginLLA](#originlla)|The Latitude in decimal degrees, Longitude in decimal degrees, and Altitude in meters of the Unity origin (0, 0, 0).|
|Private||[dmat4](https://github.com/Philip-Trettner/GlmSharp/blob/master/GlmSharp/GlmSharp/Mat4x4/dmat4.cs)|[UnityFrameToWorldFrame](#unityframetoworldframe)|The matrix to transform a vector into the Unity coordinate frame.|
|Private||[dmat4](https://github.com/Philip-Trettner/GlmSharp/blob/master/GlmSharp/GlmSharp/Mat4x4/dmat4.cs)|[WorldFrameToECEFFrame](#worldframetoecefframe)|The matrix to transform a vector from Unity to ECEF CRS.|
|Private||[dmat4](https://github.com/Philip-Trettner/GlmSharp/blob/master/GlmSharp/GlmSharp/Mat4x4/dmat4.cs)|[WorldFrameToUnityFrame](#worldframetounityframe)|The matrix to transform a vector from the Unity coordinate frame.|

[Back to Top](#georeference-system)

---

## Functions

|Access||Return|Name|Description|
|---|---|---:|---|---|
|Private||void|[Awake](#awake)()|Awake is called when the script instance is being loaded.|
|Private||[Vector3Double](https://github.com/open-dis/open-dis-csharp/blob/master/CsharpDis6/OpenDis/Dis1998/Generated/Vector3Double.cs)|[ecef_to_flatearth](#ecef_to_flatearth)([Vector3Double](https://github.com/open-dis/open-dis-csharp/blob/master/CsharpDis6/OpenDis/Dis1998/Generated/Vector3Double.cs) ecefLocation)|Transforms the given ECEF XYZ location to a flat Earth coordinate.|
|Public||[Vector3](https://docs.unity3d.com/ScriptReference/Vector3.html)|[ECEFToUnity](#eceftounity)([Vector3Double](https://github.com/open-dis/open-dis-csharp/blob/master/CsharpDis6/OpenDis/Dis1998/Generated/Vector3Double.cs) ECEFLocation, [Vector3](https://docs.unity3d.com/ScriptReference/Vector3.html) OriginRebasingOffset)|Converts ECEF coordinates to Unity coordinates.|
|Private||[Vector3Double](https://github.com/open-dis/open-dis-csharp/blob/master/CsharpDis6/OpenDis/Dis1998/Generated/Vector3Double.cs)|[flatearth_to_ecef](#flatearth_to_ecef)([Vector3Double](https://github.com/open-dis/open-dis-csharp/blob/master/CsharpDis6/OpenDis/Dis1998/Generated/Vector3Double.cs) FlatEarthCoords)|Transforms the given flat Earth coordinates to an ECEF XYZ coordinate|
|Private||[FLatLonAlt](../Structs/LatLonAlt)|[flatearth_to_geodetic](#flatearth_to_geodetic)([Vector3Double](https://github.com/open-dis/open-dis-csharp/blob/master/CsharpDis6/OpenDis/Dis1998/Generated/Vector3Double.cs) FlatEarthCoords)|Transforms the given flat Earth coordinates to geodetic Lat, Lon, Alt coordinates|
|Private||[Vector3Double](https://github.com/open-dis/open-dis-csharp/blob/master/CsharpDis6/OpenDis/Dis1998/Generated/Vector3Double.cs)|[geodetic_to_flatearth](#geodetic_to_flatearth)([FLatLonAlt](../Structs/LatLonAlt) latlonalt)|Transforms the given geodetic Lat, Lon, Alt coordinate to a flat earth coordinate|
|Public||[FEastNorthUp](../Structs/EastNorthUp.md)|[GetENUVectorsAtECEFLocation](#getenuvectorsateceflocation)([Vector3Double](https://github.com/open-dis/open-dis-csharp/blob/master/CsharpDis6/OpenDis/Dis1998/Generated/Vector3Double.cs) ECEFLocation)|Get the East, North, Up vectors at the given ECEF location.|
|Public||[FEastNorthUp](../Structs/EastNorthUp)|[GetENUVectorsAtEngineLocation](#getenuvectorsatenginelocation)([Vector3](https://docs.unity3d.com/ScriptReference/Vector3.html) UnityLocation, [Vector3](https://docs.unity3d.com/ScriptReference/Vector3.html) OriginRebasingOffset)|Get the East, North, Up vectors at the given Unity location.|
|Public||[FNorthEastDown](../Structs/NorthEastDown)|[GetNEDVectorsAtECEFLocation](#getnedvectorsateceflocation)([Vector3Double](https://github.com/open-dis/open-dis-csharp/blob/master/CsharpDis6/OpenDis/Dis1998/Generated/Vector3Double.cs) ECEFLocation)|Get the North, East, Down vectors at the given ECEF location.|
|Public||[FNorthEastDown](../Structs/NorthEastDown)|[GetNEDVectorsAtEngineLocation](#getnedvectorsatenginelocation)([Vector3](https://docs.unity3d.com/ScriptReference/Vector3.html) UnityLocation, [Vector3](https://docs.unity3d.com/ScriptReference/Vector3.html) OriginRebasingOffset)|Get the North, East, Down vectors at the given Unity location.|
|Public||[Vector3Double](https://github.com/open-dis/open-dis-csharp/blob/master/CsharpDis6/OpenDis/Dis1998/Generated/Vector3Double.cs)|[GetOriginECEF](#getoriginecef)()|Gets the ECEF location of the Unity origin.|
|Public||[FLatLonAlt](../Structs/LatLonAlt)|[GetOriginLLA](#getoriginlla)()|Gets the Lat, Lon, Alt coordinates of the Unity origin.|
|Private||string|[GetUTMLetterDesignator](#getutmletterdesignator)(double Lat)|Gets the UTM letter designator for the given latitude.|
|Private||[dmat4](https://github.com/Philip-Trettner/GlmSharp/blob/master/GlmSharp/GlmSharp/Mat4x4/dmat4.cs)|[GetWorldFrameToECEFFrame](#getworldframetoecefframe)([Vector3Double](https://github.com/open-dis/open-dis-csharp/blob/master/CsharpDis6/OpenDis/Dis1998/Generated/Vector3Double.cs) Ellisoid, [Vector3Double](https://github.com/open-dis/open-dis-csharp/blob/master/CsharpDis6/OpenDis/Dis1998/Generated/Vector3Double.cs) ECEFLocation)|Get the matrix to transform a vector from Unity to ECEF CRS.|
|Public||[FUTMCoordinates](../Structs/UTMCoordinates)|[LatLonAltToProjected](#latlonalttoprojected)([FLatLonAlt](../Structs/LatLonAlt) LatLonAltToConvert)|Converts the given Lat and Lon to UTM coordinates. Lat and Lon should be in decimal degrees.|
|Public||[Vector3](https://docs.unity3d.com/ScriptReference/Vector3.html)|[LatLonAltToUnity](#latlonalttounity)([FLatLonAlt](../Structs/LatLonAlt) LatLonAlt, [Vector3](https://docs.unity3d.com/ScriptReference/Vector3.html) OriginRebasingOffset)|Converts the given Lat, Lon, Alt coordinates to Unity coordinates.|
|Private||void|[SetupVars](#setupvars)()|Initializes the needed variables that are used for geospatial conversions.|
|Public||[Vector3Double](https://github.com/open-dis/open-dis-csharp/blob/master/CsharpDis6/OpenDis/Dis1998/Generated/Vector3Double.cs)|[UnityToECEF](#unitytoecef)([Vector3](https://docs.unity3d.com/ScriptReference/Vector3.html) UnityLocation, [Vector3](https://docs.unity3d.com/ScriptReference/Vector3.html) OriginRebasingOffset)|Converts Unity coordinates into ECEF coordinates.|
|Public||[FLatLonAlt](../Structs/LatLonAlt)|[UnityToLatLonAlt](#unitytolatlonalt)([Vector3](https://docs.unity3d.com/ScriptReference/Vector3.html) UnityLocation, [Vector3](https://docs.unity3d.com/ScriptReference/Vector3.html) OriginRebasingOffset)|Converts Unity coordinates into geodetic Lat, Lon, Alt coordinates.|

[Back to Top](#georeference-system)

---

## Details

### EARTH_FLATTENING

```c#
const double EARTH_FLATTENING = 298.257223563
```

The WGS-84 inverse flattening value of the Earth.

[Back to Top](#georeference-system)

---

### EARTH_MAJOR_AXIS

```c#
const double EARTH_MAJOR_AXIS = 6378137
```

The WGS-84 equatorial radius of the Earth in meters.

[Back to Top](#georeference-system)

---

### EARTH_MINOR_AXIS

```c#
const double EARTH_MINOR_AXIS = 6356752.314245
```

The WGS-84 polar radius of the Earth in meters.

[Back to Top](#georeference-system)

---

### EarthShape

```c#
public EEarthShape EarthShape
```

The shape of the world in the scene.

[Back to Top](#georeference-system)

---

### ECEFFrameToWorldFrame

```c#
private dmat4 ECEFFrameToWorldFrame
```

The matrix to transform a vector from ECEF CRS to Unity.

[Back to Top](#georeference-system)

---

### EPSILON

```c#
const double EPSILON = 2.2204460492503131e-016
```

Machine Epsilon - float approx 1e-7, double approx 2e-16

[Back to Top](#georeference-system)

---

### GeographicEllipsoid

```c#
private Vector3Double GeographicEllipsoid = new Vector3Double
{
    X = EARTH_MAJOR_AXIS,
    Y = EARTH_MAJOR_AXIS,
    Z = EARTH_MINOR_AXIS
}
```

Vector containing ellipsoidal information pertaining to the WGS-84 Earth.

[Back to Top](#georeference-system)

---

### OriginECEF

```c#
private Vector3Double OriginECEF
```

The ECEF location of the Unity origin.

[Back to Top](#georeference-system)

---

### OriginLLA

```c#
public FLatLonAlt OriginLLA
```

The Latitude in decimal degrees, Longitude in decimal degrees, and Altitude in meters of the Unity origin (0, 0, 0).

[Back to Top](#georeference-system)

---

### UnityFrameToWorldFrame

```c#
private dmat4 UnityFrameToWorldFrame
```

The matrix to transform a vector into the Unity coordinate frame.

[Back to Top](#georeference-system)

---

### WorldFrameToECEFFrame

```c#
private dmat4 WorldFrameToECEFFrame
```

The matrix to transform a vector from Unity to ECEF CRS.

[Back to Top](#georeference-system)

---

### WorldFrameToUnityFrame

```c#
private dmat4 WorldFrameToUnityFrame
```

The matrix to transform a vector from the Unity coordinate frame.

[Back to Top](#georeference-system)

---

### Awake

```c#
private void Awake()
```

Awake is called when the script instance is being loaded.

<https://docs.unity3d.com/ScriptReference/MonoBehaviour.Awake.html>

[Back to Top](#georeference-system)

---

### ecef_to_flatearth

```c#
private Vector3Double ecef_to_flatearth
(
    Vector3Double ecefLocation
)
```

Transforms the given ECEF XYZ location to a flat Earth coordinate.

|Parameter|Description|
|---|---|
|ecefLocation|The ECEF location to transform.|

|Returns|
|---|
|The X (East), Y (North), and Z (Up) location in a flat Earth coordinate system.|

[Back to Top](#georeference-system)

---

### ECEFToUnity

```c#
public Vector3 ECEFToUnity
(
    Vector3Double ECEFLocation,
    Vector3 OriginRebasingOffset = default
)
```

Converts ECEF coordinates to Unity coordinates.

|Parameter|Description|
|---|---|
|ECEFLocation|The ECEF location to transform.|
|OriginRebasingOffset|The offset that has been applied to the origin if any origin shifting has been performed.|

|Returns|
|---|
|The Unity coordinates.|

[Back to Top](#georeference-system)

---

### flatearth_to_ecef

```c#
private Vector3Double flatearth_to_ecef
(
    Vector3Double FlatEarthCoords
)
```

Transforms the given flat Earth coordinates to an ECEF XYZ coordinate

|Parameter|Description|
|---|---|
|FlatEarthCoords|The flat Earth X (East), Y (North), and Z (Up) coordinate to transform.|

|Returns|
|---|
|The ECEF XYZ location.|

[Back to Top](#georeference-system)

---

### flatearth_to_geodetic

```c#
private FLatLonAlt flatearth_to_geodetic
(
    Vector3Double FlatEarthCoords
)
```

Transforms the given flat Earth coordinates to geodetic Lat, Lon, Alt coordinates

|Parameter|Description|
|---|---|
|FlatEarthCoords|The flat Earth X (East), Y (North), and Z (Up) coordinate to transform.|

|Returns|
|---|
|The Lat in decimal degrees, Lon in decimal degrees, and Alt in meters.|

[Back to Top](#georeference-system)

---

### geodetic_to_flatearth

```c#
private Vector3Double geodetic_to_flatearth
(
    FLatLonAlt latlonalt
)
```

Transforms the given geodetic Lat, Lon, Alt coordinate to a flat earth coordinate

|Parameter|Description|
|---|---|
|latlonalt|The Lat in decimal degrees, Lon in decimal degrees, and Alt in meters to transform.|

|Returns|
|---|
|The X (East), Y (North), and Z (Up) location in a flat Earth coordinate system.|

[Back to Top](#georeference-system)

---

### GetENUVectorsAtECEFLocation

```c#
public FEastNorthUp GetENUVectorsAtECEFLocation
(
    Vector3Double ECEFLocation
)
```

Get the East, North, Up vectors at the given ECEF location.

|Parameter|Description|
|---|---|
|ECEFLocation|The ECEF location to get the East, North, Up vectors of.|

|Returns|
|---|
|The East, North, Up vectors in terms of Unity's coordinate system|

[Back to Top](#georeference-system)

---

### GetENUVectorsAtEngineLocation

```c#
public FEastNorthUp GetENUVectorsAtEngineLocation
(
    Vector3 UnityLocation,
    Vector3 OriginRebasingOffset = default
)
```

Get the East, North, Up vectors at the given Unity location.

|Parameter|Description|
|---|---|
|UnityLocation|The Unity location to get the East, North, Up vectors of.|
|OriginRebasingOffset|The offset that has been applied to the origin if any origin shifting has been performed.|

|Returns|
|---|
|The East, North, Up vectors in terms of Unity's coordinate system.|

[Back to Top](#georeference-system)

---

### GetNEDVectorsAtECEFLocation

```c#
public FNorthEastDown GetNEDVectorsAtECEFLocation
(
    Vector3Double ECEFLocation
)
```

Get the North, East, Down vectors at the given ECEF location.

|Parameter|Description|
|---|---|
|ECEFLocation|The ECEF location to get the North, East, Down vectors of.|

|Returns|
|---|
|The North, East, Down vectors in terms of Unity's coordinate system|

[Back to Top](#georeference-system)

---

### GetNEDVectorsAtEngineLocation

```c#
public FNorthEastDown GetNEDVectorsAtEngineLocation
(
    Vector3 UnityLocation,
    Vector3 OriginRebasingOffset = default
)
```

Get the North, East, Down vectors at the given Unity location.

|Parameter|Description|
|---|---|
|UnityLocation|The Unity location to get the North, East, Down vectors of.|
|OriginRebasingOffset|The offset that has been applied to the origin if any origin shifting has been performed.|

|Returns|
|---|
|The North, East, Down vectors in terms of Unity's coordinate system.|

[Back to Top](#georeference-system)

---

### GetOriginECEF

```c#
public Vector3Double GetOriginECEF()
```

Gets the ECEF location of the Unity origin.

[Back to Top](#georeference-system)

---

### GetOriginLLA

```c#
public FLatLonAlt GetOriginLLA()
```

Gets the Lat, Lon, Alt coordinates of the Unity origin.

[Back to Top](#georeference-system)

---

### GetUTMLetterDesignator

```c#
private string GetUTMLetterDesignator
(
    double Lat
)
```

Gets the UTM letter designator for the given latitude.

|Parameter|Description|
|---|---|
|Lat|The latitude to get the UTM letter designator of. Should be given in decimal degrees.|

|Returns|
|---|
|A string containing the UTM letter designator.|

[Back to Top](#georeference-system)

---

### GetWorldFrameToECEFFrame

```c#
private dmat4 GetWorldFrameToECEFFrame
(
    Vector3Double Ellisoid,
    Vector3Double ECEFLocation
)
```

Get the matrix to transform a vector from Unity to ECEF CRS.

|Parameter|Description|
|---|---|
|Ellisoid|The ellipsoid of the world.|
|ECEFLocation|The ECEF to get the world frame of.|

|Returns|
|---|
|The transformation matrix needed to convert Unity locations to ECEF CRS.|

[Back to Top](#georeference-system)

---

### LatLonAltToProjected

```c#
public FUTMCoordinates LatLonAltToProjected
(
    FLatLonAlt LatLonAltToConvert
)
```

Converts the given Lat and Lon to UTM coordinates. Lat and Lon should be in decimal degrees.

|Parameter|Description|
|---|---|
|LatLonAltToConvert|The Lat and Lon to convert|

|Returns|
|---|
|The UTM Coordinates.|

[Back to Top](#georeference-system)

---

### LatLonAltToUnity

```c#
public Vector3 LatLonAltToUnity
(
    FLatLonAlt LatLonAlt,
    Vector3 OriginRebasingOffset = default
)
```

Converts the given Lat, Lon, Alt coordinates to Unity coordinates.

|Parameter|Description|
|---|---|
|LatLonAlt|The Lat, Lon, Alt coordinates to transform.|
|OriginRebasingOffset|The offset that has been applied to the origin if any origin shifting has been performed.|

|Returns|
|---|
|The Unity coordinates.|

[Back to Top](#georeference-system)

---

### SetupVars

```c#
private void SetupVars()
```

Initializes the needed variables that are used for geospatial conversions.

[Back to Top](#georeference-system)

---

### UnityToECEF

```c#
public Vector3Double UnityToECEF
(
    Vector3 UnityLocation,
    Vector3 OriginRebasingOffset = default
)
```

Converts Unity coordinates into ECEF coordinates.

|Parameter|Description|
|---|---|
|UnityLocation|The Unity coordinates to transform.|
|OriginRebasingOffset|The offset that has been applied to the origin if any origin shifting has been performed.|

|Returns|
|---|
|The ECEF XYZ coordinates.|

[Back to Top](#georeference-system)

---

### UnityToLatLonAlt

```c#
public FLatLonAlt UnityToLatLonAlt
(
    Vector3 UnityLocation,
    Vector3 OriginRebasingOffset = default
)
```

Converts Unity coordinates into geodetic Lat, Lon, Alt coordinates.

|Parameter|Description|
|---|---|
|UnityLocation|The Unity coordinates to transform.|
|OriginRebasingOffset|The offset that has been applied to the origin if any origin shifting has been performed.|

|Returns|
|---|
|The Lat, Lon, Alt coordinates.|

[Back to Top](#georeference-system)

---
