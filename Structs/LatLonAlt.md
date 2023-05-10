# Lat Lon Alt

Container for Latitude, Longitude, and Altitude coordinates in double-precision (64-bit).

```c#
public struct FLatLonAlt
```

[Back to Top](#lat-lon-alt)

---

## Members

|Type|Name|Description|
|---:|---|---|
|double|[Altitude](#altitude)|The altitude value in double precision.|
|double|[Latitude](#latitude)|The latitude value in double precision.|
|double|[Longitude](#longitude)|The longitude value in double precision.|

[Back to Top](#lat-lon-alt)

---

## Constructors

|Name|Description|
|---|---|
|[FLatLonAlt](#flatlonalt)()|Default constructor|
|[FLatLonAlt](#flatlonalt-1)(double Lat, double Lon, double Alt)|Constructor that takes in double-precision lat, lon, and altitude values|
|[FLatLonAlt](#flatlonalt-2)([Vector3Double](https://github.com/open-dis/open-dis-csharp/blob/master/CsharpDis6/OpenDis/Dis1998/Generated/Vector3Double.cs) lla)|Constructor that takes in an OpenDIS Vector3Double|

[Back to Top](#lat-lon-alt)

---

## Details

### Altitude

```c#
double Altitude
```

The altitude value in double precision.

[Back to Top](#lat-lon-alt)

---

### Latitude

```c#
double Latitude
```

The latitude value in double precision.

[Back to Top](#lat-lon-alt)

---

### Longitude

```c#
double Longitude
```

The longitude value in double precision.

[Back to Top](#lat-lon-alt)

---

### FLatLonAlt

```c#
FLatLonAlt()
```

Default constructor

[Back to Top](#lat-lon-alt)

---

### FLatLonAlt

```c#
FLatLonAlt
(
	double Lat, 
	double Lon, 
	double Alt
)
```

Constructor that takes in double-precision lat, lon, and altitude values

|Parameter|Description|
|---|---|
|Alt|The altitude value in double precision.|
|Lat|The latitude value in double precision.|
|Lon|The longitude value in double precision.|

[Back to Top](#lat-lon-alt)

---

### FLatLonAlt

```c#
FLatLonAlt
(
	Vector3Double lla
)
```

Constructor that takes in an OpenDIS Vector3Double.

|Parameter|Description|
|---|---|
|lla|A Vector3Double that contains the latitude (X), longitude (Y), and altitude (Z).|

[Back to Top](#lat-lon-alt)

---
