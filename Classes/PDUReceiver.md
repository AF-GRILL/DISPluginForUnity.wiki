# PDU Receiver

The PDU Receiver is required for setting up UDP receive sockets.

```c#
public class PDUReceiver 
  : MonoBehaviour
```

## Includes

* [OpenDis.Dis1998](https://github.com/open-dis/open-dis-csharp/tree/master/CsharpDis6/OpenDis/Dis1998)
* [System](https://learn.microsoft.com/en-us/dotnet/api/system?view=net-8.0)
* [System.Net](https://learn.microsoft.com/en-us/dotnet/api/system.net?view=net-8.0)
* [UnityEngine](https://docs.unity3d.com/ScriptReference/)
* [UnityEngine.Events](https://docs.unity3d.com/ScriptReference/)

[Back to Top](#pdu-receiver)

---

## Members

|Access||Type|Name|Description|
|---|---|---:|---|---|
|Public||bool|[allowLoopback](#allowloopback)|Whether or not packets sent by the local machine should be processed.|
|Public||bool|[autoConnectAtStart](#autoconnectatstart)|Whether or not to auto connect the receive address on start.|
|Private||[DISGameManager](./DISGameManager)|[disManagerScript](#dismanagerscript)|A reference to the [DISGameManager](./DISGameManager) script|
|Private||IPAddress|[ipAddress](#ipaddress)|The .Net container for the IP Address to use for receiving UDP messages.|
|Public||string|[ipAddressString](#ipaddressstring)|The IP Address to receive UDP packets from. An IP Address of 0.0.0.0 listens to all connection on the specified port.|
|Public||string|[multicastAddress](#multicastaddress)|The multicast address to receive UDP packets from. DIS transient multicast groups range from 224.252.0.0 - 224.255.255.255 per IANA standards.|
|Private||[PDUProcessor](./PDUProcessor)|[pduProcessor](#pduprocessor)|A reference to the [PDUProcessor](./PDUProcessor) script.|
|Public||int|[port](#port)|The Port to receive UDP packets from. Valid Port ranges are from 1024 to 65535.|
|Private||[UDPReceiverMulti](./UDPReceiverMulti)|[receiver](#receiver)|The UDP Receiver Multi class that this PDU Receiver is registered to.|
|Public||bool|[useMulticast](#usemulticast)|Whether or not multicast should be used with this receive socket.|

[Back to Top](#pdu-receiver)

---

## Events

|Event Type|Event Name|Description|
|---|---|---|
|[UnityEvent](https://docs.unity3d.com/ScriptReference/Events.UnityEvent.html)\<Exception>|[OnFailedToConnect](#onfailedtoconnect)|Called if the UDP receiver fails to connect to the given IP Address/Port.|

## Functions

|Access||Return|Name|Description|
|---|---|---:|---|---|
|Public||void|[FailedToConnect](#failedtoconnect)(Exception ex)|Called when the UDP receiver fails to connect to the given IP Address/port.|
|Private||void|[OnApplicationQuit](#onapplicationquit)()|Sent to all GameObjects before the application quits. Unity calls this message when play mode is stopped.|
|Private||void|[ProcessDISPacket](#processdispacket)([Pdu](https://github.com/open-dis/open-dis-csharp/blob/master/CsharpDis6/OpenDis/Dis1998/Generated/Pdu.cs) PDUPacketToProcess)|Process newly received DIS PDU packets.|
|Private||void|[Start](#start)()|Start is called on the frame when a script is enabled just before any of the Update methods are called the first time.|
|Public||void|[startUDPReceiver](#startudpreceiver)()|Initializes the UDP Receiver with the specified variables and begins listening for UDP messages.|
|Public||void|[stopUDPReceiver](#stopudpreceiver)()|Stops the UDP receiver.|
|Private||void|[Update](#update)()|Update is called every frame, if the MonoBehaviour is enabled.|

[Back to Top](#pdu-receiver)

---

## Details

### AllowLoopback

```c#
public bool allowLoopback = false
```

Whether or not packets sent by the local machine should be processed.

[Back to Top](#pdu-receiver)

---

### AutoConnectAtStart

```c#
public bool autoConnectAtStart = true
```

Whether or not to auto connect the receive address on start.

[Back to Top](#pdu-receiver)

---

### DISManagerScript

```c#
private DISGameManager disManagerScript
```

A reference to the [DISGameManager](./DISGameManager) script

[Back to Top](#pdu-receiver)

---

### IPAddress

```c#
private IPAddress ipAddress
```

The .Net container for the IP Address to use for receiving UDP messages.

[Back to Top](#pdu-receiver)

---

### IPAddressString

```c#
public string ipAddressString = "0.0.0.0"
```

The IP Address to receive UDP packets from. An IP Address of 0.0.0.0 listens to all connection on the specified port.

[Back to Top](#pdu-receiver)

---

### MulticastAddress

```c#
public string multicastAddress = "224.252.0.1"
```

The multicast address to receive UDP packets from. DIS transient multicast groups range from 224.252.0.0 - 224.255.255.255 per IANA standards.

[Back to Top](#pdu-receiver)

---

### PDUProcessor

```c#
private PDUProcessor pduProcessor
```

A reference to the [PDUProcessor](./PDUProcessor) script.

[Back to Top](#pdu-receiver)

---

### Port

```c#
public int port = 3000
```

The Port to receive UDP packets from. Valid Port ranges are from 1024 to 65535.

[Back to Top](#pdu-receiver)

---

### Receiver

```c#
private UDPReceiverMulti.UDPReceiverMulti receiver
```

The UDP Receiver Multi class that this PDU Receiver is registered to.

[Back to Top](#pdu-receiver)

---

### UseMulticast

```c#
public bool useMulticast = false
```

Whether or not multicast should be used with this receive socket.

[Back to Top](#pdu-receiver)

---

### OnFailedToConnect

```c#
public UnityEvent<Exception> OnFailedToConnect
```

Called if the UDP receiver fails to connect to the given IP Address/Port.

|Parameter|Description|
|---|---|
|Exception|The exception that contains the reasoning behind why the UDP receiver failed to connect.|

[Back to Top](#pdu-receiver)

---

### FailedToConnect

```c#
public void FailedToConnect
(
    Exception ex
)
```

Called when the UDP receiver fails to connect to the given IP Address/port.

|Parameter|Description|
|---|---|
|Exception|The exception that contains the reasoning behind why the UDP receiver failed to connect.|

[Back to Top](#pdu-receiver)

---

### OnApplicationQuit

```c#
private void OnApplicationQuit()
```

Sent to all GameObjects before the application quits. Unity calls this message when play mode is stopped.

<https://docs.unity3d.com/ScriptReference/MonoBehaviour.OnApplicationQuit.html>

[Back to Top](#pdu-receiver)

---

### ProcessDISPacket

```c#
private void ProcessDISPacket
(
    Pdu PDUPacketToProcess
)
```

Process newly received DIS PDU packets.

|Parameter|Description|
|---|---|
|PDUPacketToProcess|The PDU packet to process to determine the type of.|

[Back to Top](#pdu-receiver)

---

### Start

```c#
private void Start()
```

Start is called on the frame when a script is enabled just before any of the Update methods are called the first time.

<https://docs.unity3d.com/ScriptReference/MonoBehaviour.Start.html>

[Back to Top](#pdu-receiver)

---

### StartUDPReceiver

```c#
public void startUDPReceiver()
```

Initializes the UDP Receiver with the specified variables and begins listening for UDP messages.

[Back to Top](#pdu-receiver)

---

### StopUDPReceiver

```c#
public void stopUDPReceiver()
```

Stops the UDP receiver.

[Back to Top](#pdu-receiver)

---

### Update

```c#
void Update()
```

Update is called every frame, if the MonoBehaviour is enabled.

<https://docs.unity3d.com/ScriptReference/MonoBehaviour.Update.html>

[Back to Top](#pdu-receiver)

---
