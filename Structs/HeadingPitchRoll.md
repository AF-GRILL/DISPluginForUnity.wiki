# Heading Pitch Roll

Contains information for the 3-dimensional rotation values for heading, pitch, and roll.

```c#
public struct FHeadingPitchRoll
```

[Back to Top](#heading-pitch-roll)

---

## Members

|Type|Name|Description|
|---:|---|---|
|float|[Heading](#heading)|The heading (yaw) value.|
|float|[Pitch](#pitch)|The pitch value.|
|float|[Roll](#roll)|The roll value.|

[Back to Top](#heading-pitch-roll)

---

## Constructors

|Name|Description|
|---|---|
|[FHeadingPitchRoll](#fheadingpitchroll)()|Default constructor|
|[FHeadingPitchRoll](#fheadingpitchroll-1)(float Heading, float Pitch, float Roll)|Constructor that takes in float-precision heading, pitch, and roll values|
|[FHeadingPitchRoll](#fheadingpitchroll-2)([Orientation](https://github.com/open-dis/open-dis-csharp/blob/master/CsharpDis6/OpenDis/Dis1998/Generated/Orientation.cs) InOrientation)|Constructor that takes in an OpenDIS Orientation value.|

[Back to Top](#heading-pitch-roll)

---

## Details

### Heading

```c#
float Heading
```

The heading (yaw) value.

Category: `GRILL DIS|Structs`

[Back to Top](#heading-pitch-roll)

---

### Pitch

```c#
float Pitch
```

The pitch value.

Category: `GRILL DIS|Structs`

[Back to Top](#heading-pitch-roll)

---

### Roll

```c#
float Roll
```

The roll value.

Category: `GRILL DIS|Structs`

[Back to Top](#heading-pitch-roll)

---

### FHeadingPitchRoll

```c#
FHeadingPitchRoll()
```

Default constructor

[Back to Top](#heading-pitch-roll)

---

### FHeadingPitchRoll

```c#
FHeadingPitchRoll
(
	float Heading, 
	float Pitch, 
	float Roll
)
```

Constructor that takes in float-precision heading, pitch, and roll ECEF values

|Parameter|Description|
|---|---|
|Heading|The heading (yaw) value.|
|Pitch|The pitch value.|
|Roll|The roll value.|

[Back to Top](#heading-pitch-roll)

---

### FHeadingPitchRoll

```c#
FHeadingPitchRoll
(
	Orientation InOrientation
)
```

Constructor that takes in an OpenDIS Orientation value.

|Parameter|Description|
|---|---|
|InOrientation|The OpenDIS Orientation value that holds the heading (psi), pitch (theta), and roll (phi) values.|

[Back to Top](#heading-pitch-roll)

---
