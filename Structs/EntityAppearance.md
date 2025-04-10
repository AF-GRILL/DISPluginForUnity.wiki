# Entity Appearance

Container for Entity Appearance information. This record is related to Platforms of the Air Domain.

```c#
public struct FEntityAppearance
```

[Back to Top](#entity-appearance)

---

## Members

|Type|Name|Description|
|---:|---|---|
|[EEntityDamage](../Enums/EntityDamage)|[Damage](#damage)|Describes the damaged appearance of an entity|
|bool|[FirePowerKilled](#fire-power-killed)|Describes the visual effects characteristic of Fire-power kills|
|int|[HatchState](#hatch-state)|Describes the state of the hatch|
|bool|[IsDeactivated](#is-deactivated)|Describes the state if a platform|
|bool|[IsEngineSmoking](#is-engine-smoking)|Describes whether or not the engine is emitting smoke|
|bool|[IsFlaming](#is-flaming)|Describes whether flames are rising from an entity|
|bool|[IsFrozen](#is-frozen)|Describes the Frozen status of a platform|
|bool|[IsLandingGearExtended](#is-landing-gear-extended)|Describes whether the landing gear is wholly retracted or extended|
|bool|[IsSmoking](#is-smoking)|Describes status or location of smoke emanating from an entity|
|bool|[LightCollision](#light-collision)|Describes whether anti-collision lights are on or off|
|bool|[LightPrimary](#light-primary)|Describes whether landing lights are on or off|
|bool|[LightSecondary](#light-secondary)|Describes whether navigation lights are on or off|
|bool|[MobilityKilled](#mobility-killed)|Describes visual effects characteristic of Mobility Kills|
|bool|[PaintScheme](#paint-scheme)|Describes the paint scheme of the entity|
|int|[RawVal](#raw-val)|The raw value describing the Entity's Appearance|
|int|[Trailing](#trailing)|Describes the size of trailing effects from an entity. Trailing effects include dust clouds for land platforms, wakes for surface platforms, rocket flames for guided munitions, contrails and ionization trails for air platforms, etc.|

[Back to Top](#entity-appearance)

---

## Constructors

|Name|Description|
|---|---|
|[FEntityAppearance](#fentityappearance)(int val)|Constructor that takes in the entity appearance as an integer.|

## Functions

|Return|Name|Description|
|---:|---|---|
|int|[getField](#get-field)(int val, int mask, int pos)|Gets the bit at the given position of the given value using the given mask.|
|bool|[getField](#get-field-1)(int val, int pos)|Gets the bit at the given position of the given value.|
|int|[UpdateValue](#update-value)()|Updates [RawVal](#raw-val) based on the current variable conditions.|

[Back to Top](#entity-appearance)

---

## Details

### Damage

```c#
EEntityDamage Damage
```

Describes the damaged appearance of an entity

[Back to Top](#entity-appearance)

---

### Fire Power Killed

```c#
bool FirePowerKilled
```

Describes the visual effects characteristic of Fire-power kills

[Back to Top](#entity-appearance)

---

### Hatch State

```c#
int HatchState
```

Describes the state of the hatch

[Back to Top](#entity-appearance)

---

### Is Deactivated

```c#
bool IsDeactivated
```

Describes the state if a platform

[Back to Top](#entity-appearance)

---

### Is Engine Smoking

```c#
bool IsEngineSmoking
```

Describes whether or not the engine is emitting smoke

[Back to Top](#entity-appearance)

---

### Is Flaming

```c#
bool IsFlaming
```

Describes whether flames are rising from an entity

[Back to Top](#entity-appearance)

---

### Is Frozen

```c#
bool IsFrozen
```

Describes the Frozen status of a platform

[Back to Top](#entity-appearance)

---

### Is Landing Gear Extended

```c#
bool IsLandingGearExtended
```

Describes whether the landing gear is wholly retracted or extended

[Back to Top](#entity-appearance)

---

### Is Smoking

```c#
bool IsSmoking
```

Describes status or location of smoke emanating from an entity

[Back to Top](#entity-appearance)

---

### Light Collision

```c#
bool LightCollision
```

Describes whether anti-collision lights are on or off

[Back to Top](#entity-appearance)

---

### Light Primary

```c#
bool LightPrimary
```

Describes whether landing lights are on or off

[Back to Top](#entity-appearance)

---

### Light Secondary

```c#
bool LightSecondary
```

Describes whether navigation lights are on or off

[Back to Top](#entity-appearance)

---

### Mobility Killed

```c#
bool MobilityKilled
```

Describes visual effects characteristic of Mobility Kills

[Back to Top](#entity-appearance)

---

### Paint Scheme

```c#
bool PaintScheme
```

Describes the paint scheme of the entity

[Back to Top](#entity-appearance)

---

### Raw Val

```c#
int32 RawVal
```

The raw value describing the Entity's Appearance

[Back to Top](#entity-appearance)

---

### Trailing

```c#
int Trailing
```

Describes the size of trailing effects from an entity. Trailing effects include dust clouds for land platforms, wakes for surface platforms, rocket flames for guided munitions, contrails and ionization trails for air platforms, etc.

[Back to Top](#entity-appearance)

---

### FEntityAppearance

```c#
FEntityAppearance
(
  int val
)
```

Constructor that takes in the entity appearance as an unsigned integer.

|Parameter|Description|
|---|---|
|val|The entity appearance as an integer.|

[Back to Top](#entity-appearance)

---

### Get Field

```c#
static int getField
(
  int val,
  int mask,
  int pos
)
```

Constructor that takes in the entity appearance as an unsigned integer.

|Parameter|Description|
|---|---|
|val|The value to get the bit position from.|
|mask|The mask to apply to the position.|
|pos|The position of the bit to get.|

|Returns|
|The integer value of the masked bits at the given position|

[Back to Top](#entity-appearance)

---

### Get Field

```c#
static bool getField
(
  int val,
  int pos
)
```

Constructor that takes in the entity appearance as an unsigned integer.

|Parameter|Description|
|---|---|
|val|The value to get check the specific bit of.|
|pos|The position of the bit to check.|

|Returns|
|Whether or not the bit at the given position is set|

[Back to Top](#entity-appearance)

---

### Update Value

```c#
int UpdateValue()
```

Updates [RawVal](#raw-val) based on the current variable conditions.

|Returns|
|The updated [RawVal](#raw-val).|

[Back to Top](#entity-appearance)

---
