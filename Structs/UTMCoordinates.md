# UTM Coordinates

Contains information for Universal Transverse Mercator (UTM) coordinates.

```c#
public struct FUTMCoordinates
```

[Back to Top](#utm-coordinates)

---

## Members

|Type|Name|Description|
|---:|---|---|
|double|[Easting](#easting)|The phi (roll) value.|
|double|[Northing](#northing)|The psi (heading) value.|
|string|[Zone](#zone)|The theta (pitch) value.|

[Back to Top](#utm-coordinates)

---

## Constructors

|Name|Description|
|---|---|
|[FUTMCoordinates](#futmcoordinates)()|Default constructor|
|[FUTMCoordinates](#futmcoordinates-1)(double UTMEasting, double UTMNorthing, string UTMZone)|Constructor that takes in individual values for the UTM easting, northing, and zone.|

[Back to Top](#utm-coordinates)

---

## Details

### Easting

```c#
double Easting
```

The UTM Easting value.

[Back to Top](#utm-coordinates)

---

### Northing

```c#
double Northing
```

The UTM Northing value.

[Back to Top](#utm-coordinates)

---

### Zone

```c#
string Zone
```

The UTM Zone that the easting and northing values are relative to.

[Back to Top](#utm-coordinates)

---

### FUTMCoordinates

```c#
FUTMCoordinates()
```

Default constructor

[Back to Top](#utm-coordinates)

---

### FUTMCoordinates

```c#
FUTMCoordinates
(
	double UTMEasting, 
	double UTMNorthing, 
	string UTMZone
)
```

Constructor that takes in individual values for the UTM easting, northing, and zone.

|Parameter|Description|
|---|---|
|UTMEasting|The UTM easting value.|
|UTMNorthing|The UTM northing value.|
|UTMZone|The UTM Zone that the easting and northing values are relative to.|

[Back to Top](#utm-coordinates)

---
