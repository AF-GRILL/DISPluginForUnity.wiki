# PDU Sender

The PDU Sender is required for setting up UDP send sockets.

```c#
public class PDUSender
  : MonoBehaviour
```

## Includes

* [OpenDis.Core](https://github.com/open-dis/open-dis-csharp/tree/master/CsharpDis6/OpenDis/Core)
* [OpenDis.Dis1998](https://github.com/open-dis/open-dis-csharp/tree/master/CsharpDis6/OpenDis/Dis1998)
* [System](https://learn.microsoft.com/en-us/dotnet/api/system?view=net-8.0)
* [System.Collections.Concurrent](https://learn.microsoft.com/en-us/dotnet/api/system.collections.concurrent?view=net-8.0)
* [System.Net](https://learn.microsoft.com/en-us/dotnet/api/system.net?view=net-8.0)
* [System.Net.Sockets](https://learn.microsoft.com/en-us/dotnet/api/system.net.sockets?view=net-8.0)
* [System.Threading](https://learn.microsoft.com/en-us/dotnet/api/system.threading?view=net-8.0)
* [UnityEngine](https://docs.unity3d.com/ScriptReference/)
* [UnityEngine.Events](https://docs.unity3d.com/ScriptReference/)

[Back to Top](#pdu-sender)

---

## Members

|Access||Type|Name|Description|
|---|---|---:|---|---|
|Public||bool|[autoConnectAtStart](#autoconnectatstart)|Whether or not to auto connect the receive address on start.|
|Public||[EConnectionType](../Enums/ConnectionType)|[ConnectionType](#connectiontype)|The type of connection used in sending out the PDUs.|
|Private||[DataOutputStream](https://github.com/open-dis/open-dis-csharp/blob/master/CsharpDis6/OpenDis/Utilities/DataOutputStream.cs)|[dos](#dos)|The data stream that is used to convert PDUs to bytes prior to emitting them as UDP packets.|
|Private||Exception|[exception](#exception)|The exception that is used if the PDU Sender fails at some point during its runtime. Contains reasoning behind the failure.|
|Public||string|[ipAddressString](#ipaddressstring)|The IP Address to receive UDP packets from. An IP Address of 0.0.0.0 listens to all connection on the specified port.|
|Public||int|[maxQueueSize](#maxqueuesize)|The maximum number of queued PDUs before the most recent ones get removed.|
|Private||ConcurrentQueue\<byte[]>|[pdus](#pdus)|The concurrent queue that houses all PDUs that are awaiting being sent on the network.|
|Public||short|[multicastTtl](#multicastttl)|Time to Live for emitted packets if multicast is used.|
|Public||int|[port](#port)|The Port to receive UDP packets from. Valid Port ranges are from 1024 to 65535.|
|Private||bool|[sending](#sending)|Whether or not the PDU Sender is currently sending PDUs.|
|Private||Thread|[thread](#thread)|The thread that is responsible for running the PDU Sender.|

[Back to Top](#pdu-sender)

---

## Events

|Event Type|Event Name|Description|
|---|---|---|
|[UnityEvent](https://docs.unity3d.com/ScriptReference/Events.UnityEvent.html)\<Exception>|[OnFailedToConnect](#onfailedtoconnect)|Called if the UDP sender fails to connect to the given IP Address/Port.|

## Functions

|Access||Return|Name|Description|
|---|---|---:|---|---|
|Private||void|[Awake](#awake)()|Awake is called when the script instance is being loaded.|
|Public||void|[ChangeAddress](#changeaddress)(string IP, int port)|Changes the IP of the UDP Sender safely|
|Public||void|[Init](#init)()|Starts up the thread from the desired ip.|
|Public||bool|[IsConnected](#isconnected)()|Gets whether or not the PDU Sender is currently connected.|
|Private|Static|IPAddress|[LocalIPAddress](#localipaddress)()|Gets the local ip address of the machine the UDP sender is being run on.|
|Private||void|[OnApplicationQuit](#onapplicationquit)()|Sent to all GameObjects before the application quits. Unity calls this message when play mode is stopped.|
|Private||void|[SenderWork](#senderwork)(IPAddress targetIP)|Method run by the [thread](#thread).|
|Public||void|[SendPdu](#sendpdu)(AcknowledgePdu pdu)|Method to send AcknowledgePDUs.|
|Public||void|[SendPdu](#sendpdu-1)(ActionRequestPdu pdu)|Method to send ActionRequestPDUs.|
|Public||void|[SendPdu](#sendpdu-2)(ActionResponsePdu pdu)|Method to send ActionResponsePDUs.|
|Public||void|[SendPdu](#sendpdu-3)(CollisionPdu pdu)|Method to send CollisionPDUs.|
|Public||void|[SendPdu](#sendpdu-4)(CommentPdu pdu)|Method to send CommentPDUs.|
|Public||void|[SendPdu](#sendpdu-5)(CreateEntityPdu pdu)|Method to send CreateEntityPDUs.|
|Public||void|[SendPdu](#sendpdu-6)(DataPdu pdu)|Method to send DataPDUs.|
|Public||void|[SendPdu](#sendpdu-7)(DataQueryPdu pdu)|Method to send DataQueryPDUs.|
|Public||void|[SendPdu](#sendpdu-8)(DesignatorPdu pdu)|Method to send DesignatorPDUs.|
|Public||void|[SendPdu](#sendpdu-9)(DetonationPdu pdu)|Method to send DetonationPDUs.|
|Public||void|[SendPdu](#sendpdu-10)(ElectronicEmissionsPdu pdu)|Method to send ElectronicEmissionsPDUs.|
|Public||void|[SendPdu](#sendpdu-11)(EntityStatePdu pdu)|Method to send EntityStatePDUs.|
|Public||void|[SendPdu](#sendpdu-12)(EntityStateUpdatePdu pdu)|Method to send EntityStateUpdatePDUs.|
|Public||void|[SendPdu](#sendpdu-13)(EventReportPdu pdu)|Method to send EventReportPDUs.|
|Public||void|[SendPdu](#sendpdu-14)(FirePdu pdu)|Method to send FirePDUs.|
|Public||void|[SendPdu](#sendpdu-15)(ReceiverPdu pdu)|Method to send ReceiverPDUs.|
|Public||void|[SendPdu](#sendpdu-16)(RemoveEntityPdu pdu)|Method to send RemoveEntityPDUs.|
|Public||void|[SendPdu](#sendpdu-17)(RepairCompletePdu pdu)|Method to send RepairCompletePDUs.|
|Public||void|[SendPdu](#sendpdu-18)(RepairResponsePdu pdu)|Method to send RepairResponsePDUs.|
|Public||void|[SendPdu](#sendpdu-19)(ResupplyCancelPdu pdu)|Method to send ResupplyCancelPDUs.|
|Public||void|[SendPdu](#sendpdu-20)(ResupplyOfferPdu pdu)|Method to send ResupplyOfferPDUs.|
|Public||void|[SendPdu](#sendpdu-21)(ResupplyReceivedPdu pdu)|Method to send ResupplyReceivedPDUs.|
|Public||void|[SendPdu](#sendpdu-22)(ServiceRequestPdu pdu)|Method to send ServiceRequestPDUs.|
|Public||void|[SendPdu](#sendpdu-23)(SetDataPdu pdu)|Method to send SetDataPDUs.|
|Public||void|[SendPdu](#sendpdu-24)(SignalPdu pdu)|Method to send SignalPDUs.|
|Public||void|[SendPdu](#sendpdu-25)(StartResumePdu pdu)|Method to send StartResumePDUs.|
|Public||void|[SendPdu](#sendpdu-26)(StopFreezePdu pdu)|Method to send StopFreezePDUs.|
|Public||void|[SendPdu](#sendpdu-27)(TransmitterPdu pdu)|Method to send TransmitterPDUs.|
|Public||void|[Stop](#stop)()|Stops the thread and disconnects.|

[Back to Top](#pdu-sender)

---

## Details

### AutoConnectAtStart

```c#
public bool autoConnectAtStart = true
```

Whether or not to auto connect the receive address on start.

[Back to Top](#pdu-sender)

---

### ConnectionType

```c#
public EConnectionType connectionType
```

The type of connection used in sending out the PDUs.

[Back to Top](#pdu-sender)

---

### DOS

```c#
private DataOutputStream dos = new DataOutputStream(Endian.Big)
```

The data stream that is used to convert PDUs to bytes prior to emitting them as UDP packets.

[Back to Top](#pdu-sender)

---

### Exception

```c#
private Exception exception
```

The exception that is used if the PDU Sender fails at some point during its runtime. Contains reasoning behind the failure.

[Back to Top](#pdu-sender)

---

### IPAddressString

```c#
public string ipAddressString = "0.0.0.0"
```

The IP Address to receive UDP packets from. An IP Address of 0.0.0.0 listens to all connection on the specified port.

[Back to Top](#pdu-sender)

---

### MaxQueueSize

```c#
public int maxQueueSize = 1 * 1024
```

The maximum number of queued PDUs before the most recent ones get removed.

[Back to Top](#pdu-sender)

---

### PDUs

```c#
private ConcurrentQueue<byte[]> pdus
```

The concurrent queue that houses all PDUs that are awaiting being sent on the network.

[Back to Top](#pdu-sender)

---

### MulticastTTL

```c#
public int multicastTtl = 255
```

Time to Live for emitted packets if multicast is used.

[Back to Top](#pdu-sender)

---

### Port

```c#
public int port = 3000
```

The Port to receive UDP packets from. Valid Port ranges are from 1024 to 65535.

[Back to Top](#pdu-sender)

---

### Sending

```c#
private bool sending = true
```

Whether or not the PDU Sender is currently sending PDUs.

[Back to Top](#pdu-sender)

---

### Thread

```c#
private Thread thread
```

The thread that is responsible for running the PDU Sender.

[Back to Top](#pdu-sender)

---

### OnFailedToConnect

```c#
public UnityEvent<Exception> OnFailedToConnect
```

Called if the UDP sender fails to connect to the given IP Address/Port.

|Parameter|Description|
|---|---|
|Exception|The exception that contains the reasoning behind why the UDP sender failed to connect.|

[Back to Top](#pdu-sender)

---

### Awake

```c#
private void Awake()
```

Awake is called when the script instance is being loaded.

<https://docs.unity3d.com/ScriptReference/MonoBehaviour.Awake.html>

[Back to Top](#pdu-sender)

---

### ChangeAddress

```c#
public void ChangeAddress
(
    string IP,
    int port
)
```

Changes the IP of the UDP Sender safely

|Parameter|Description|
|---|---|
|IP|The new IP to change the UDP sender to.|
|port|The new port to change the UDP sender to.|

[Back to Top](#pdu-sender)

---

### Init

```c#
public void Init()
```

Starts up the thread from the desired ip.

[Back to Top](#pdu-sender)

---

### IsConnected

```c#
public bool IsConnected()
```

Gets whether or not the PDU Sender is currently connected.

|Returns|
|---|
|Whether or not the PDU Sender is currently connected.|

[Back to Top](#pdu-sender)

---

### LocalIPAddress

```c#
private static IPAddress LocalIPAddress()
```

Gets the local ip address of the machine the UDP sender is being run on.

|Returns|
|---|
|The local ip address of the machine the UDP sender is being run on.|

[Back to Top](#pdu-sender)

---

### OnApplicationQuit

```c#
private void OnApplicationQuit()
```

Sent to all GameObjects before the application quits. Unity calls this message when play mode is stopped.

<https://docs.unity3d.com/ScriptReference/MonoBehaviour.OnApplicationQuit.html>

[Back to Top](#pdu-sender)

---

### SenderWork

```c#
private void SenderWork
(
    IPAddress targetIP
)
```

Method run by the [thread](#thread).

|Parameter|Description|
|---|---|
|targetIP|The target IP to connect the UDP sender to if Unicast or Multicast is being used.|

[Back to Top](#pdu-sender)

---

### SendPdu

```c#
public void SendPdu
(
    AcknowledgePdu pdu
)
```

Method to send AcknowledgePDUs.

|Parameter|Description|
|---|---|
|pdu|The AcknowledgePDU to send out.|

[Back to Top](#pdu-sender)

---

### SendPdu

```c#
public void SendPdu
(
    ActionRequestPdu pdu
)
```

Method to send ActionRequestPDUs.

|Parameter|Description|
|---|---|
|pdu|The ActionRequestPDU to send out.|

[Back to Top](#pdu-sender)

---

### SendPdu

```c#
public void SendPdu
(
    ActionResponsePdu pdu
)
```

Method to send ActionResponsePDUs.

|Parameter|Description|
|---|---|
|pdu|The ActionResponsePDU to send out.|

[Back to Top](#pdu-sender)

---

### SendPdu

```c#
public void SendPdu
(
    CollisionPdu pdu
)
```

Method to send CollisionPDUs.

|Parameter|Description|
|---|---|
|pdu|The CollisionPDU to send out.|

[Back to Top](#pdu-sender)

---

### SendPdu

```c#
public void SendPdu
(
    CommentPdu pdu
)
```

Method to send CommentPDUs.

|Parameter|Description|
|---|---|
|pdu|The CommentPDU to send out.|

[Back to Top](#pdu-sender)

---

### SendPdu

```c#
public void SendPdu
(
    CreateEntityPdu pdu
)
```

Method to send CreateEntityPDUs.

|Parameter|Description|
|---|---|
|pdu|The CreateEntityPDU to send out.|

[Back to Top](#pdu-sender)

---

### SendPdu

```c#
public void SendPdu
(
    DataPdu pdu
)
```

Method to send DataPDUs.

|Parameter|Description|
|---|---|
|pdu|The DataPDU to send out.|

[Back to Top](#pdu-sender)

---

### SendPdu

```c#
public void SendPdu
(
    DataQueryPdu pdu
)
```

Method to send DataQueryPDUs.

|Parameter|Description|
|---|---|
|pdu|The DataQueryPDU to send out.|

[Back to Top](#pdu-sender)

---

### SendPdu

```c#
public void SendPdu
(
    DesignatorPdu pdu
)
```

Method to send DesignatorPDUs.

|Parameter|Description|
|---|---|
|pdu|The DesignatorPDU to send out.|

[Back to Top](#pdu-sender)

---

### SendPdu

```c#
public void SendPdu
(
    DetonationPdu pdu
)
```

Method to send DetonationPDUs.

|Parameter|Description|
|---|---|
|pdu|The DetonationPDU to send out.|

[Back to Top](#pdu-sender)

---

### SendPdu

```c#
public void SendPdu
(
    ElectronicEmissionsPdu pdu
)
```

Method to send ElectronicEmissionsPDUs.

|Parameter|Description|
|---|---|
|pdu|The ElectronicEmissionsPDU to send out.|

[Back to Top](#pdu-sender)

---

### SendPdu

```c#
public void SendPdu
(
    EntityStatePdu pdu
)
```

Method to send EntityStatePDUs.

|Parameter|Description|
|---|---|
|pdu|The EntityStatePDU to send out.|

[Back to Top](#pdu-sender)

---

### SendPdu

```c#
public void SendPdu
(
    EntityStateUpdatePdu pdu
)
```

Method to send EntityStateUpdatePDUs.

|Parameter|Description|
|---|---|
|pdu|The EntityStateUpdatePDU to send out.|

[Back to Top](#pdu-sender)

---

### SendPdu

```c#
public void SendPdu
(
    EventReportPdu pdu
)
```

Method to send EventReportPDUs.

|Parameter|Description|
|---|---|
|pdu|The EventReportPDU to send out.|

[Back to Top](#pdu-sender)

---

### SendPdu

```c#
public void SendPdu
(
    FirePdu pdu
)
```

Method to send FirePDUs.

|Parameter|Description|
|---|---|
|pdu|The FirePDU to send out.|

[Back to Top](#pdu-sender)

---

### SendPdu

```c#
public void SendPdu
(
    ReceiverPdu pdu
)
```

Method to send ReceiverPDUs.

|Parameter|Description|
|---|---|
|pdu|The ReceiverPDU to send out.|

[Back to Top](#pdu-sender)

---

### SendPdu

```c#
public void SendPdu
(
    RemoveEntityPdu pdu
)
```

Method to send RemoveEntityPDUs.

|Parameter|Description|
|---|---|
|pdu|The RemoveEntityPDU to send out.|

[Back to Top](#pdu-sender)

---

### SendPdu

```c#
public void SendPdu
(
    RepairCompletePdu pdu
)
```

Method to send RepairCompletePDUs.

|Parameter|Description|
|---|---|
|pdu|The RepairCompletePDU to send out.|

[Back to Top](#pdu-sender)

---

### SendPdu

```c#
public void SendPdu
(
    RepairResponsePdu pdu
)
```

Method to send RepairResponsePDUs.

|Parameter|Description|
|---|---|
|pdu|The RepairResponsePDU to send out.|

[Back to Top](#pdu-sender)

---

### SendPdu

```c#
public void SendPdu
(
    ResupplyCancelPdu pdu
)
```

Method to send ResupplyCancelPDUs.

|Parameter|Description|
|---|---|
|pdu|The ResupplyCancelPDU to send out.|

[Back to Top](#pdu-sender)

---

### SendPdu

```c#
public void SendPdu
(
    ResupplyOfferPdu pdu
)
```

Method to send ResupplyOfferPDUs.

|Parameter|Description|
|---|---|
|pdu|The ResupplyOfferPDU to send out.|

[Back to Top](#pdu-sender)

---

### SendPdu

```c#
public void SendPdu
(
    ResupplyReceivedPdu pdu
)
```

Method to send ResupplyReceivedPDUs.

|Parameter|Description|
|---|---|
|pdu|The ResupplyReceivedPDU to send out.|

[Back to Top](#pdu-sender)

---

### SendPdu

```c#
public void SendPdu
(
    ServiceRequestPdu pdu
)
```

Method to send ServiceRequestPDUs.

|Parameter|Description|
|---|---|
|pdu|The ServiceRequestPDU to send out.|

[Back to Top](#pdu-sender)

---

### SendPdu

```c#
public void SendPdu
(
    SetDataPdu pdu
)
```

Method to send SetDataPDUs.

|Parameter|Description|
|---|---|
|pdu|The SetDataPDU to send out.|

[Back to Top](#pdu-sender)

---

### SendPdu

```c#
public void SendPdu
(
    SignalPdu pdu
)
```

Method to send SignalPDUs.

|Parameter|Description|
|---|---|
|pdu|The SignalPDU to send out.|

[Back to Top](#pdu-sender)

---

### SendPdu

```c#
public void SendPdu
(
    StartResumePdu pdu
)
```

Method to send StartResumePDUs.

|Parameter|Description|
|---|---|
|pdu|The StartResumePDU to send out.|

[Back to Top](#pdu-sender)

---

### SendPdu

```c#
public void SendPdu
(
    StopFreezePdu pdu
)
```

Method to send StopFreezePDUs.

|Parameter|Description|
|---|---|
|pdu|The StopFreezePDU to send out.|

[Back to Top](#pdu-sender)

---

### SendPdu

```c#
public void SendPdu
(
    TransmitterPdu pdu
)
```

Method to send TransmitterPDUs.

|Parameter|Description|
|---|---|
|pdu|The TransmitterPDU to send out.|

[Back to Top](#pdu-sender)

---

### Stop

```c#
public void Stop()
```

Stops the thread and disconnects.

[Back to Top](#pdu-sender)

---
