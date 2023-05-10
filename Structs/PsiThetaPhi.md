# Psi Theta Phi

Contains information for the 3-dimensional rotation values for psi, theta, and phi.

```c#
public struct FPsiThetaPhi
```

[Back to Top](#psi-theta-phi)

---

## Members

|Type|Name|Description|
|---:|---|---|
|float|[Phi](#phi)|The phi (roll) value.|
|float|[Psi](#psi)|The psi (heading) value.|
|float|[Theta](#theta)|The theta (pitch) value.|

[Back to Top](#psi-theta-phi)

---

## Constructors

|Name|Description|
|---|---|
|[FPsiThetaPhi](#fpsithetaphi)()|Default constructor|
|[FPsiThetaPhi](#fpsithetaphi-1)(float Psi, float Theta, float Phi)|Constructor that takes in float-precision psi, theta, phi values.|
|[FPsiThetaPhi](#fpsithetaphi-2)([Orientation](https://github.com/open-dis/open-dis-csharp/blob/master/CsharpDis6/OpenDis/Dis1998/Generated/Orientation.cs) InOrientation)|Constructor that takes in an OpenDIS Orientation value.|

[Back to Top](#psi-theta-phi)

---

## Details

### Phi

```c#
float Phi
```

The phi (roll) value.

[Back to Top](#psi-theta-phi)

---

### Psi

```c#
float Psi
```

The psi (heading) value.

[Back to Top](#psi-theta-phi)

---

### Theta

```c#
float Theta
```

The theta (pitch) value.

[Back to Top](#psi-theta-phi)

---

### FPsiThetaPhi

```c#
FPsiThetaPhi()
```

Default constructor

[Back to Top](#psi-theta-phi)

---

### FPsiThetaPhi

```c#
FPsiThetaPhi
(
	float Psi,
	float Theta, 
	float Phi
)
```

Constructor that takes in float-precision psi, theta, phi values

|Parameter|Description|
|---|---|
|Psi|The psi (heading) value.|
|Theta|The theta (pitch) value.|
|Phi|The phi (roll) value.|

[Back to Top](#psi-theta-phi)

---

### FPsiThetaPhi

```c#
FPsiThetaPhi(Orientation InOrientation)
```

Constructor that takes in an OpenDIS Orientation value.

|Parameter|Description|
|---|---|
|InOrientation|The OpenDIS Orientation value that holds the psi, theta, and phi values.|

[Back to Top](#psi-theta-phi)

---
