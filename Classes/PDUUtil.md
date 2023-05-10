# PDU Util

Class that holds common utilities for PDUs.

```c#
public static class PDUUtil
```

## Includes

* [OpenDis.Dis1998](https://github.com/open-dis/open-dis-csharp/tree/master/CsharpDis6/OpenDis/Dis1998)
* [System](https://learn.microsoft.com/en-us/dotnet/api/system?view=net-8.0)
* [System.Text](https://learn.microsoft.com/en-us/dotnet/api/system.text?view=net-8.0)

[Back to Top](#pdu-util)

---

## Members

|Access||Type|Name|Description|
|---|---|---:|---|---|
|Public|const|string|[DELIMITER_PERIOD](#delimiter_period)|Constant field that contains a the "." character.|

[Back to Top](#pdu-util)

---

## Functions

|Access||Return|Name|Description|
|---|---|---:|---|---|
|Public|Static|[EntityStatePdu](https://github.com/open-dis/open-dis-csharp/blob/master/CsharpDis6/OpenDis/Dis1998/Generated/EntityStatePdu.cs)|[DeepCopyEntityStatePDU](#deepcopyentitystatepdu)([EntityStatePdu](https://github.com/open-dis/open-dis-csharp/blob/master/CsharpDis6/OpenDis/Dis1998/Generated/EntityStatePdu.cs) EntityStatePDUIn)|Deep copies an Entity State PDU.|
|Public|Static|UInt64|[EntityIDToUInt64](#entityidtouint64)([FEntityID](../Structs/EntityID) entityID)|Converts a DIS Entity ID to a UInt64.|
|Public|Static|UInt64|[EntityTypeToUInt64](#entitytypetouint64)([FEntityType](../Structs/EntityType) entityType)|Converts a DIS Entity Type to a UInt64.|
|Public|Static|string|[getEntityStatePDUMarkingSAE](#getentitystatepdumarkingsae)([EntityStatePdu](https://github.com/open-dis/open-dis-csharp/blob/master/CsharpDis6/OpenDis/Dis1998/Generated/EntityStatePdu.cs) entityStatePdu)|Gets the Marking and Entity ID from the given Entity State PDU and converts them to a combined string.|
|Public|Static|string|[getEntityTypeAsString](#getentitytypeasstring)([EntityStatePdu](https://github.com/open-dis/open-dis-csharp/blob/master/CsharpDis6/OpenDis/Dis1998/Generated/EntityStatePdu.cs) entityStatePdu)|Gets the Entity Type from the given Entity State PDU and converts it to a string.|
|Public|Static|string|[getMarkingAsString](#getmarkingasstring)([EntityStatePdu](https://github.com/open-dis/open-dis-csharp/blob/master/CsharpDis6/OpenDis/Dis1998/Generated/EntityStatePdu.cs) entityStatePdu)|Gets the Marking from the given Entity State PDU and converts it to a string.|
|Public|Static|[Marking](https://github.com/open-dis/open-dis-csharp/blob/master/CsharpDis6/OpenDis/Dis1998/Generated/Marking.cs)|[getStringAsMarking](#getstringasmarking)(string stringToConvert)|Converts a given string to a DIS Marking.|
|Public|Static|UInt64|[ThreeUShortsToUInt64](#threeushortstouint64)(ushort low, ushort mid, ushort high)|Converts the given ushorts to a UInt64.|
|Public|Static|string|[UInt64ToString](#uint64tostring)(UInt64 uInt64)|Converts the given UInt64 to a string.|

[Back to Top](#pdu-util)

---

## Details

### DELIMITER_PERIOD

```c#
public const string DELIMITER_PERIOD = "."
```

Constant field that contains a the "." character.

[Back to Top](#pdu-util)

---

### DeepCopyEntityStatePDU

```c#
public static EntityStatePdu DeepCopyEntityStatePDU
(
    EntityStatePdu EntityStatePDUIn
)
```

Deep copies an Entity State PDU.

|Parameter|Description|
|---|---|
|EntityStatePDUIn|The Entity State PDU to make a deep copy of.|

|Returns|
|---|
|The deep copied Entity State PDU.|

[Back to Top](#pdu-util)

---

### EntityIDToUInt64

```c#
public static UInt64 EntityIDToUInt64
(
    EntityID entityID
)
```

Converts a DIS Entity ID to a UInt64.

|Parameter|Description|
|---|---|
|entityID|The Entity ID to convert.|

|Returns|
|---|
|The UInt64 representation of the Entity ID.|

[Back to Top](#pdu-util)

---

### EntityTypeToUInt64

```c#
public static UInt64 EntityTypeToUInt64
(
    EntityType entityType
)
```

Converts a DIS Entity Type to a UInt64.

|Parameter|Description|
|---|---|
|entityType|The Entity Type to convert.|

|Returns|
|---|
|The UInt64 representation of the Entity Type.|

[Back to Top](#pdu-util)

---

### GetEntityStatePDUMarkingSAE

```c#
public static string getEntityStatePDUMarkingSAE
(
    EntityStatePdu entityStatePdu
)
```

Gets the Marking and Entity ID from the given Entity State PDU and converts them to a combined string.

|Parameter|Description|
|---|---|
|entityStatePdu|The Entity State PDU to get the string representation of the Marking and Entity ID from.|

|Returns|
|---|
|The string representation of the Marking and Entity ID.|

[Back to Top](#pdu-util)

---

### GetEntityTypeAsString

```c#
public static string getEntityTypeAsString
(
    EntityStatePdu entityStatePdu
)
```

Gets the Entity Type from the given Entity State PDU and converts it to a string.

|Parameter|Description|
|---|---|
|entityStatePdu|The Entity State PDU to get the string representation of the Entity Type from.|

|Returns|
|---|
|The string representation of the Entity Type.|

[Back to Top](#pdu-util)

---

### GetMarkingAsString

```c#
public static string getMarkingAsString
(
    EntityStatePdu entityStatePdu
)
```

Gets the Marking from the given Entity State PDU and converts it to a string.

|Parameter|Description|
|---|---|
|entityStatePdu|The Entity State PDU to get the string representation of the Marking from.|

|Returns|
|---|
|The string representation of the Marking.|

[Back to Top](#pdu-util)

---

### GetStringAsMarking

```c#
public static Marking getStringAsMarking
(
    string stringToConvert
)
```

Converts a given string to a DIS Marking.

|Parameter|Description|
|---|---|
|stringToConvert|The string to convert to a DIS Marking.|

|Returns|
|---|
|The DIS Marking.|

[Back to Top](#pdu-util)

---

### ThreeUShortsToUInt64

```c#
public static UInt64 ThreeUShortsToUInt64
(
    ushort low,
    ushort mid,
    ushort high
)
```

Converts the given ushorts to a UInt64.

|Parameter|Description|
|---|---|
|low|The least significant 16 bits.|
|mid|The middle 16 bits.|
|high|The most significant 16 bits.|

|Returns|
|---|
|The UInt64 representation of the 3 given ushorts.|

[Back to Top](#pdu-util)

---

### UInt64ToString

```c#
public static string UInt64ToString
(
    UInt64 uInt64
)
```

Converts the given UInt64 to a string.

|Parameter|Description|
|---|---|
|uInt64|The UInt64 to convert to a string.|

|Returns|
|---|
|The string representation of the UInt64.|

[Back to Top](#pdu-util)

---
