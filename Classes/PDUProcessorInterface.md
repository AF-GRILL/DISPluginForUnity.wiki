# PDU Processor Interface

The PRU Processor Interface is used to notify all [PDUProcessors](./PDUProcessor) when a new UDP Packet is received.

```c#
interface PDUProcessorInterface
```

[Back to Top](#pdu-processor-interface)

---

## Members

None

[Back to Top](#pdu-processor-interface)

---

## Functions

|Access||Return|Name|Description|
|---|---|---:|---|---|
|Public||void|[OnUDPPacketReceived](#onudppacketreceived)(byte[] bytes, UDPReceiverMulti.[UDPReceiverMulti](./UDPReceiverMulti) udpReceiverMulti)|Called when a new UDP packet is received.|

[Back to Top](#pdu-processor-interface)

---

## Details

### OnUDPPacketReceived

```c#
void OnUDPPacketReceived
(
    byte[] bytes,
    UDPReceiverMulti.UDPReceiverMulti udpReceiverMulti
)
```

Called when a new UDP packet is received.

|Parameter|Description|
|---|---|
|bytes|The contents of the UDP packet represented as a byte array.|
|udpReceiverMulti|The [UDPReceiveMulti](./UDPReceiverMulti) that received the UDP packet.|

[Back to Top](#pdu-processor-interface)

---
