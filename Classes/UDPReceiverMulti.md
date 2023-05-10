# UDP Receiver Multi

A class to handle receiving UDP packets via UDP sockets.

```cpp
class UDPReceiverMulti
```

## Includes

* [System](https://learn.microsoft.com/en-us/dotnet/api/system?view=net-8.0)
* [System.Collections.Generic](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic?view=net-8.0)
* [System.Net](https://learn.microsoft.com/en-us/dotnet/api/system.net?view=net-8.0)
* [System.Net.Sockets](https://learn.microsoft.com/en-us/dotnet/api/system.net.sockets?view=net-8.0)
* [System.Threading](https://learn.microsoft.com/en-us/dotnet/api/system.threading?view=net-8.0)
* [UnityEngine.Events](https://docs.unity3d.com/ScriptReference/)

[Back to Top](#udp-receiver-multi)

---

## Members

|Access||Type|Name|Description|
|---|---|---:|---|---|
|Private||bool|[allowLoopback](#allowloopback)|Whether or not packets sent by the local machine should be processed.|
|Public||bool|[AllowLoopback](#allowloopback-1)|Public getter/setter for [allowLoopback](#allowloopback).|
|Private||UdpClient|[client](#client)|The UdpClient being used for receiving UDP packets.|
|Private||IPEndPoint|[epReceive](#epreceive)|The IP endpoint being used for receiving UDP packets.|
|Private||Exception|[Exception](#exception)|The exception that is used if the PDU Sender fails at some point during its runtime. Contains reasoning behind the failure.|
|Public||IPAddress|[ipAddress](#ipaddress)|The .Net container for the IP Address to use for receiving UDP messages.|
|Public||IPAddress|[IPAddress](#ipaddress-1)|Public getter/setter for [ipAddress](#ipaddress).|
|Private||bool|[isCancelled](#iscancelled)|Whether or not the thread for receiving UDP packets should be cancelled.|
|Private||string|[LocalIPAddress](#localipaddress)|The IP address of the local machine that the UDP Receiver Multi is being run on.|
|Private||int|[MAX_QUEUE_SIZE](#max_queue_size)|The maximum number of queued PDUs before the most recent ones get removed.|
|Public||string|[multicastAddress](#multicastaddress)|The multicast address to receive UDP packets from. DIS transient multicast groups range from 224.252.0.0 - 224.255.255.255 per IANA standards.|
|Public||string|[MulticastAddress](#multicastaddress-1)|Public getter/setter for [multicastAddress](#multicastaddress).|
|||List\<[PDUProcessorInterface](./PDUProcessorInterface)>|[pduProcessors](#pduprocessors)|List that contains all PDU Processors that will get informed when a new UDP packet is received by this UDP Receiver Multi.|
|Public||int|[port](#port)|The Port to receive UDP packets from. Valid Port ranges are from 1024 to 65535.|
|Public||int|[Port](#port-1)|Public getter/setter for [Port](#port).|
|Private||Thread|[receiveThread](#receivethread)|The thread that is responsible for running the PDU receiver.|
|Private||[ConcurrentList](./ConcurrentList)\<byte[]>|[udpPacketList](#udppacketlist)|The concurrent queue that houses all PDUs that have been received and are awaiting being processed.|
|Public||bool|[useMulticast](#usemulticast)|Whether or not multicast should be used with this receive socket.|
|Public||bool|[UseMulticast](#usemulticast-1)|Public getter/setter for [useMulticast](#usemulticast).|

[Back to Top](#udp-receiver-multi)

---

## Constructors

|Access|Name|Description|
|---|---|---|
|Public|[UDPReceiverMulti](#udpreceivermulti)(IPAddress ipAddress, int port, IPAddress multicastAddress, bool useMulticast, bool allowLoopback)|Initializes a new UDP Receiver Multi with the given information.|

## Events

|Delegate Name|Event Name|Description|
|---|---|---|
|[UnityEvent](https://docs.unity3d.com/ScriptReference/Events.UnityEvent.html)\<Exception>|[OnFailedToConnect](#onfailedtoconnect)|Called if the UDP receiver fails to connect to the given IP Address/Port.|

[Back to Top](#udp-receiver-multi)

## Functions

|Access||Return|Name|Description|
|---|---|---:|---|---|
|Private||void|[asyncReceive](#asyncreceive)(IAsyncResult result)|The function being used by the [UdpClient](#client) as the async callback when a new UDP message is received.|
|Private||void|[BeginReceive](#beginreceive)()|Initializes info needed on the [receiveThread](#receivethread) when it is started up.|
|Public||void|[beginReceiving](#beginreceiving)()|Starts the [receiveThread](#receivethread) for receiving UDP messages.|
|Public||void|[registerPDUProcessor](#registerpduprocessor)([PDUProcessorInterface](./PDUProcessorInterface) pduProcessor)|Registers a new PDU Processor that will have received PDUs sent to it.|
|Public||void|[StopReceiving](#stopreceiving)()|Stops receiving new UDP packets and closes associated threads.|
|Public||void|[unregisterPDUProcessor](#unregisterpduprocessor)([PDUProcessorInterface](./PDUProcessorInterface) pduProcessor)|Unregisters a PDU Processor from the UDP Receiver Multi.|

[Back to Top](#udp-receiver-multi)

---

## Details

### AllowLoopback

```c#
private bool allowLoopback
```

Whether or not packets sent by the local machine should be processed.

[Back to Top](#udp-receiver-multi)

---

### AllowLoopback

```c#
public bool AllowLoopback
```

Public getter/setter for [allowLoopback](#allowloopback).

[Back to Top](#udp-receiver-multi)

---

### Client

```c#
private UdpClient client
```

The UdpClient being used for receiving UDP packets.

[Back to Top](#udp-receiver-multi)

---

### EpReceive

```c#
private IPEndPoint epReceive
```

The IP endpoint being used for receiving UDP packets.

[Back to Top](#udp-receiver-multi)

---

### Exception

```c#
private Exception exception
```

The exception that is used if the PDU Sender fails at some point during its runtime. Contains reasoning behind the failure.

[Back to Top](#udp-receiver-multi)

---

### IPAddress

```c#
private IPAddress ipAddress
```

The .Net container for the IP Address to use for receiving UDP messages.

[Back to Top](#udp-receiver-multi)

---

### IPAddress

```c#
public IPAddress IPAddress
```

Public getter/setter for [ipAddress](#ipaddress).

[Back to Top](#udp-receiver-multi)

---

### IsCancelled

```c#
private bool isCancelled
```

Whether or not the thread for receiving UDP packets should be cancelled.

[Back to Top](#udp-receiver-multi)

---

### LocalIPAddress

```c#
private string LocalIPAddress
```

The IP address of the local machine that the UDP Receiver Multi is being run on.

[Back to Top](#udp-receiver-multi)

---

### MAX_QUEUE_SIZE

```c#
private static int MAX_QUEUE_SIZE = 1 * 1024
```

The maximum number of queued PDUs before the most recent ones get removed.

[Back to Top](#udp-receiver-multi)

---

### MulticastAddress

```c#
private IPAddress multicastAddress
```

The multicast address to receive UDP packets from. DIS transient multicast groups range from 224.252.0.0 - 224.255.255.255 per IANA standards.

[Back to Top](#udp-receiver-multi)

---

### MulticastAddress

```c#
public IPAddress MulticastAddress
```

Public getter/setter for [multicastAddress](#multicastaddress).

[Back to Top](#udp-receiver-multi)

---

### PDUProcessors

```c#
List<PDUProcessorInterface> pduProcessors
```

List that contains all PDU Processors that will get informed when a new UDP packet is received by this UDP Receiver Multi.

[Back to Top](#udp-receiver-multi)

---

### Port

```c#
private int port
```

The Port to receive UDP packets from. Valid Port ranges are from 1024 to 65535.

[Back to Top](#udp-receiver-multi)

---

### Port

```c#
public int Port
```

Public getter/setter for [Port](#port).

[Back to Top](#udp-receiver-multi)

---

### ReceiveThread

```c#
private Thread receiveThread
```

The thread that is responsible for running the PDU receiver.

[Back to Top](#udp-receiver-multi)

---

### UDPPacketList

```c#
private ConcurrentList<byte[]> udpPacketList
```

The concurrent queue that houses all PDUs that have been received and are awaiting being processed.

[Back to Top](#udp-receiver-multi)

---

### UseMulticast

```c#
private bool useMulticast
```

Whether or not multicast should be used with this receive socket.

[Back to Top](#udp-receiver-multi)

---

### UseMulticast

```c#
public bool UseMulticast
```

Public getter/setter for [useMulticast](#usemulticast).

[Back to Top](#udp-receiver-multi)

---

### UDPReceiverMulti

```c#
public UDPReceiverMulti
(
    IPAddress ipAddress,
    int port,
    IPAddress multicastAddress,
    bool useMulticast,
    bool allowLoopback
)
```

Initializes a new UDP Receiver Multi with the given information.

|Parameter|Description|
|---|---|
|ipAddress|The IP Address to use for receiving UDP messages.|
|port|The Port to receive UDP packets from.|
|multicastAddress|The multicast address to receive UDP packets from if multicast is enabled.|
|useMulticast|Whether or not multicast should be used with this receive socket.|
|allowLoopback|Whether or not packets sent by the local machine should be processed.|

[Back to Top](#udp-receiver-multi)

---

### OnFailedToConnect

```c#
public UnityEvent<Exception> OnFailedToConnect
```

Called if the UDP receiver fails to connect to the given IP Address/Port.

|Parameter|Description|
|---|---|
|Exception|The exception that contains the reasoning behind why the UDP receiver failed to connect.|

[Back to Top](#udp-receiver-multi)

---

### AsyncReceive

```c#
private void asyncReceive
(
    IAsyncResult result
)
```

The function being used by the [UdpClient](#client) as the async callback when a new UDP message is received.

|Parameter|Description|
|---|---|
|result|The result of the asynchronous operation.|

[Back to Top](#udp-receiver-multi)

---

### BeginReceive

```c#
private void BeginReceive()
```

Initializes info needed on the [receiveThread](#receivethread) when it is started up.

[Back to Top](#udp-receiver-multi)

---

### BeginReceiving

```c#
public void beginReceiving()
```

Starts the [receiveThread](#receivethread) for receiving UDP messages.

[Back to Top](#udp-receiver-multi)

---

### RegisterPDUProcessor

```c#
public void registerPDUProcessor
(
    PDUProcessorInterface pduProcessor
)
```

Registers a new PDU Processor that will have received PDUs sent to it.

|Parameter|Description|
|---|---|
|pduProcessor|The new PDU Processor to register.|

[Back to Top](#udp-receiver-multi)

---

### StopReceiving

```c#
public void stopReceiving()
```

Stops receiving new UDP packets and closes associated threads.

[Back to Top](#udp-receiver-multi)

---

### UnregisterPDUProcessor

```c#
public void unregisterPDUProcessor
(
    PDUProcessorInterface pduProcessor
)
```

Unregisters a PDU Processor from the UDP Receiver Multi.

|Parameter|Description|
|---|---|
|pduProcessor|The PDU Processor to unregister.|

[Back to Top](#udp-receiver-multi)

---
