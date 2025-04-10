# Entity State Sending Mode

Holds enums for dictating type of sending modes usable by the [DIS Send Component](../Classes/DISSendComponent).

```c#
public enum EEntityStateSendingMode
{
	None,
	EntityStatePDU,
	EntityStateUpdatePDU
};
```

---

## Values

|Name|Description|
|---:|---|
|None|Don't send out any automatic Entity State PDU updates.|
|EntityStatePDU|Send out automatic Entity State PDU updates.|
|EntityStateUpdatePDU|Send out automatic Entity State Update PDU updates.|

---
