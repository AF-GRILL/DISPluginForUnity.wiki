# Concurrent List

Houses functionality to implement thread safe concurrent lists. Utilized in the [UDPReceiverMulti](./UDPReceiverMulti) class.

```c#
public class ConcurrentList<T> 
    : IList<T>, IDisposable
```

## Includes

* [System](https://learn.microsoft.com/en-us/dotnet/api/system?view=net-8.0)
* [System.Collections](https://learn.microsoft.com/en-us/dotnet/api/system.collections?view=net-7.0)
* [System.Collections.Generic](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic?view=net-7.0)
* [System.Threading](https://learn.microsoft.com/en-us/dotnet/api/system.threading?view=net-7.0)

[Back to Top](#concurrent-list)

---

## Members

|Access||Type|Name|Description|
|---|---|---:|---|---|
|Private|readonly|List\<T\>|[_list](#_list)|The list to house entries.|
|Private|readonly|[ReaderWriterLockSlim](https://learn.microsoft.com/en-us/dotnet/api/system.threading.readerwriterlockslim?view=net-7.0)|[_lock](#_lock)|The lock to verify the list is not access by multiple threads simultaneously.|
|Public||int|[Count](#count)|The number of entries contained in the list.|
|Public||bool|[IsReadOnly](#isreadonly)|Whether or not the list is read only.|

[Back to Top](#concurrent-list)

---

## Constructors

|Access|Name|Description|
|---|---|---|
|Public|[ConcurrentList](#concurrentlist)()|Default constructor|
|Public|[ConcurrentList](#concurrentlist-1)(int capacity)|Initializes a concurrent list with the specified capacity.|
|Public|[ConcurrentList](#concurrentlist-2)(IEnumerable\<T\> items)|Initializes a concurrent list with the specified items.|

## Destructors

|Name|Description|
|---|---|
|[~ConcurrentList](#concurrentlist-3)()|Default destructor|

## Functions

|Access||Return|Name|Description|
|---|---|---:|---|---|
|Public||void|[Add](#add)(T item)|Adds a new entry into the list.|
|Public||void|[Clear](#clear)()|Clears all entries from the list.|
|Public||bool|[Contains](#contains)(T item)|Gets whether or not the list contains the given item.|
|Public||void|[CopyTo](#copyto)(T[] array, int arrayIndex)|Copies the list to the given array, starting at the given array index.|
|Public||void|[Dispose](#dispose)()|Public function to release all resources used by the [_lock](#_lock) variable. Calls the private [Dispose](#dispose-1) function.|
|Private||void|[Dispose](#dispose-1)(bool disposing)|Private function to release all resources used by the [_lock](#_lock) variable.|
|Public||IEnumerator\<T\>|[GetEnumerator](#getenumerator)()|Returns an enumerator that iterates through the list.|
|||IEnumerator|[IEnumerable.GetEnumerator](#ienumerablegetenumerator)()|Returns an enumerator that iterates through the list.|
|Public||int|[IndexOf](#indexof)(T item)|Gets the index of the given item in the list.|
|Public||void|[Insert](#insert)(int index, T item)|Inserts the given item into the specified index of the list.|
|Public||bool|[Remove](#remove)(T item)|Removes the given item from the list.|
|Public||void|[RemoveAt](#removeat)(int index)|Removes the item from the list at the given location.|

[Back to Top](#concurrent-list)

---

## Details

### _list

```c#
private readonly List<T> _list
```

The list to house entries.

[Back to Top](#concurrent-list)

---

### _lock

```c#
private readonly ReaderWriterLockSlim _lock
```

The lock to verify the list is not access by multiple threads simultaneously.

[Back to Top](#concurrent-list)

---

### Count

```c#
public int Count
```

The numer of entries contained in the list.

[Back to Top](#concurrent-list)

---

### IsReadOnly

```c#
public bool IsReadOnly
```

Whether or not the list is read only.

[Back to Top](#concurrent-list)

---

### ConcurrentList

```c#
ConcurrentList()
```

Default constructor.

[Back to Top](#concurrent-list)

---

### ConcurrentList

```c#
ConcurrentList
(
	int Capacity
)
```

Initializes a concurrent list with the specified capacity.

|Parameter|Description|
|---|---|
|Capacity|The capacity to initialize the list with.|

[Back to Top](#concurrent-list)

---

### ConcurrentList

```c#
ConcurrentList
(
	IEnumerable<T> items
)
```

Initializes a concurrent list with the specified items.

|Parameter|Description|
|---|---|
|items|The items to intitialize the list with.|

[Back to Top](#concurrent-list)

---

### ~ConcurrentList

```c#
~ConcurrentList()
```

Default destructor.

[Back to Top](#concurrent-list)

---

### Add

```c#
public void Add
(
    T item
)
```

Adds a new entry into the list.

|Parameter|Description|
|---|---|
|item|The item to add to the list.|

[Back to Top](#concurrent-list)

---

### Clear

```c#
public void Clear()
```

Clears all entries from the list.

[Back to Top](#concurrent-list)

---

### Contains

```c#
public bool Contains
(
    T item
)
```

Gets whether or not the list contains the given item.

|Parameter|Description|
|---|---|
|item|The item to search for in the list.|

|Returns|
|---|
|Whether or not the item is contained in the list.|

[Back to Top](#concurrent-list)

---

### CopyTo

```c#
public void CopyTo
(
    T[] array,
    int arrayIndex
)
```

Copies the list to the given array, starting at the given array index.

|Parameter|Description|
|---|---|
|array|The array to copy the list items to.|
|arrayIndex|The index of the array to begin copying at.|

[Back to Top](#concurrent-list)

---

### Dispose

```c#
public void Dispose()
```

Public function to release all resources used by the [_lock](#_lock) variable. Calls the private [Dispose](#dispose-1) function.

[Back to Top](#concurrent-list)

---

### Dispose

```c#
public void Dispose
(
    bool disposing
)
```

Adds a new entry into the list.

|Parameter|Description|
|---|---|
|disposing|Whether or not the common language runtime will call the finalizer for the specified object.|

[Back to Top](#concurrent-list)

---

### GetEnumerator

```c#
public IEnumerator<T> GetEnumerator()
```

Returns an enumerator that iterates through the list.

[Back to Top](#concurrent-list)

---

### IEnumerable.GetEnumerator

```c#
IEnumerator IEnumerable.GetEnumerator()
```

Returns an enumerator that iterates through the list.

[Back to Top](#concurrent-list)

---

### IndexOf

```c#
public int IndexOf
(
    T item
)
```

Gets the index of the given item in the list.

|Parameter|Description|
|---|---|
|item|The item to get the index of in the list.|

|Returns|
|---|
|The location of the item in the list. Returns -1 if not found.|

[Back to Top](#concurrent-list)

---

### Insert

```c#
public void Insert
(
    int index, 
    T item
)
```

Inserts the given item into the specified index of the list.

|Parameter|Description|
|---|---|
|index|The location in the list to insert the item at.|
|item|The item to add to the list.|

[Back to Top](#concurrent-list)

---

### Remove

```c#
public bool Remove
(
    T item
)
```

Removes the given item from the list.

|Parameter|Description|
|---|---|
|item|The item to remove from the list.|

|Returns|
|---|
|Whether or not an item was removed from the list.|

[Back to Top](#concurrent-list)

---

### RemoveAt

```c#
public void RemoveAt
(
    int index
)
```

Removes the item from the list at the given location.

|Parameter|Description|
|---|---|
|index|The location to remove an item from in the list.|

[Back to Top](#concurrent-list)

---
