# PDU Processor

A class to handle receiving PDUs and triggers the appropriate events

```c#
class PDUProcessor 
	: PDUProcessorInterface
```

## Includes

* [OpenDis.Core](https://github.com/open-dis/open-dis-csharp/tree/master/CsharpDis6/OpenDis/Core)
* [OpenDis.Dis1998](https://github.com/open-dis/open-dis-csharp/tree/master/CsharpDis6/OpenDis/Dis1998)
* [System.Collections.Concurrent](https://learn.microsoft.com/en-us/dotnet/api/system.collections.concurrent?view=net-8.0)

[Back to Top](#pdu-processor)

---

## Members

|Access||Type|Name|Description|
|---|---|---:|---|---|
|Private|readonly|[MessageDelegate](https://learn.microsoft.com/en-us/dotnet/api/microsoft.bot.builder.formflow.messagedelegate-1?view=botbuilder-dotnet-3.0)|[_pduDelegate](#_pdudelegate)|The message delegate that gets called when a new UDP packet is received.|
|Private|readonly|[ConcurrentQueue](https://learn.microsoft.com/en-us/dotnet/api/system.collections.concurrent.concurrentqueue-1?view=net-7.0)\<[Pdu](https://github.com/open-dis/open-dis-csharp/blob/master/CsharpDis6/OpenDis/Dis1998/Generated/Pdu.cs)\>|[_pduMessageQueue](#_pdumessagequeue)|The message queue that contains new UDP packets.|

[Back to Top](#pdu-processor)

---

## Constructors

|Access|Name|Description|
|---|---|---|
|Public|[PDUProcessor](#pduprocessor)([MessageDelegate](https://learn.microsoft.com/en-us/dotnet/api/microsoft.bot.builder.formflow.messagedelegate-1?view=botbuilder-dotnet-3.0) pduDelegate)|Constructor that takes in the Message Delegate to call when a new UDP packet is received.|

## Functions

|Access||Return|Name|Description|
|---|---|---:|---|---|
|Public||void|[CheckForUpdates](#checkforupdates)()|Function that checks the [_pduMessageQueue](#_pdumessagequeue) for new UDP messages.|
|Public||void|[OnUDPPacketReceived](#onudppacketreceived)(byte[] bytes, UDPReceiverMulti.[UDPReceiverMulti](./UDPReceiverMulti) udpReceiverMulti)|Called when a new UDP packet is received.|

[Back to Top](#pdu-processor)

---

## Details

### _pduDelegate

```c#
private readonly MessageDelegate _pduDelegate
```

The message delegate that gets called when a new UDP packet is received.

[Back to Top](#pdu-processor)

---

### _pduMessageQueue

```c#
private readonly ConcurrentQueue<Pdu> _pduMessageQueue
```

The message queue that contains new UDP packets.

[Back to Top](#pdu-processor)

---

### PDUProcessor

```c#
public PDUProcessor
(
	MessageDelegate pduDelegate
)
```

Constructor that takes in the Message Delegate to call when a new UDP packet is received.

|Parameter|Description|
|---|---|
|pduDelegate|The message delegate that should get called when a new UDP packet is received.|

[Back to Top](#pdu-processor)

---

### CheckForUpdates

```c#
public void CheckForUpdates()
```

Function that checks the [_pduMessageQueue](#_pdumessagequeue) for new UDP messages.

[Back to Top](#pdu-processor)

---

### OnUDPPacketReceived

```c#
public void OnUDPPacketReceived
(
	byte[] receivedBytes,
	UDPReceiverMulti.UDPReceiverMulti udpReceiverMulti
)
```

Called when a new UDP packet is received.

|Parameter|Description|
|---|---|
|receivedBytes|The contents of the UDP packet represented as a byte array.|
|udpReceiverMulti|The [UDPReceiveMulti](./UDPReceiverMulti) that received the UDP packet.|

[Back to Top](#pdu-processor)

---
