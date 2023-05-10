# Concurrent Enumerator

Houses functionality to implement thread safe concurrent enumerators. Utilized in the [ConcurrentList](./ConcurrentList) class.

```c#
public class ConcurrentEnumerator<T> 
    : IEnumerator<T>
```

## Includes

* [System](https://learn.microsoft.com/en-us/dotnet/api/system?view=net-8.0)
* [System.Collections](https://learn.microsoft.com/en-us/dotnet/api/system.collections?view=net-7.0)
* [System.Collections.Generic](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic?view=net-7.0)
* [System.Threading](https://learn.microsoft.com/en-us/dotnet/api/system.threading?view=net-7.0)

[Back to Top](#concurrent-enumerator)

---

## Members

|Access||Type|Name|Description|
|---|---|---:|---|---|
|Private|readonly|List\<T\>|[_inner](#_inner)|The enumerator that is thread safe.|
|Private|readonly|[ReaderWriterLockSlim](https://learn.microsoft.com/en-us/dotnet/api/system.threading.readerwriterlockslim?view=net-7.0)|[_lock](#_lock)|The lock to verify the enumerator is not access by multiple threads simultaneously.|
|Public||T|[Current](#current)|Gets the element in the collection at the current position of the enumerator.|
|||object|[IEnumerator.Current](#ienumeratorcurrent)|Gets the element in the collection at the current position of the enumerator.|

[Back to Top](#concurrent-enumerator)

---

## Constructors

|Access|Name|Description|
|---|---|---|
|Public|[ConcurrentEnumerator](#concurrentenumerator)(IEnumerable\<T\> inner, [ReaderWriterLockSlim](https://learn.microsoft.com/en-us/dotnet/api/system.threading.readerwriterlockslim?view=net-7.0) @lock)|Initializes a concurrent enumerator for the specified list.|

## Functions

|Access||Return|Name|Description|
|---|---|---:|---|---|
|Public||void|[Dispose](#dispose)()|Releases all resources used by the [_lock](#_lock) variable.|
|Public||bool|[MoveNext](#movenext)()|Advances the enumerator to the next element of the collection.|
|Public||void|[Reset](#reset)()|Sets the enumerator to its initial position, which is before the first element in the collection.|

[Back to Top](#concurrent-enumerator)

---

## Details

### _inner

```c#
private readonly IEnumerator<T> _inner
```

The enumerator that is thread safe.

[Back to Top](#concurrent-enumerator)

---

### _lock

```c#
private readonly ReaderWriterLockSlim _lock
```

The lock to verify the list is not access by multiple threads simultaneously.

[Back to Top](#concurrent-enumerator)

---

### Current

```c#
public T Current
```

Gets the element in the collection at the current position of the enumerator.

[Back to Top](#concurrent-enumerator)

---

### IEnumerator.Current

```c#
object IEnumerator.Current
```

Gets the element in the collection at the current position of the enumerator.

[Back to Top](#concurrent-enumerator)

---

### ConcurrentEnumerator

```c#
ConcurrentEnumerator()
```

Initializes a concurrent enumerator for the specified list.

[Back to Top](#concurrent-enumerator)

---

### Dispose

```c#
public void Dispose()
```

Releases all resources used by the [_lock](#_lock) variable.

[Back to Top](#concurrent-enumerator)

---

### MoveNext

```c#
public bool MoveNext()
```

Advances the enumerator to the next element of the collection.

|Returns|
|---|
|Whether or not the enumerator was successfully advanced to the next element.|

[Back to Top](#concurrent-enumerator)

---

### Reset

```c#
public void Reset()
```

Sets the enumerator to its initial position, which is before the first element in the collection.

[Back to Top](#concurrent-enumerator)

---
