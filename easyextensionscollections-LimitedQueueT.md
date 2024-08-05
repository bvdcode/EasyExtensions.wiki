# LimitedQueue&lt;T&gt; `Public class`

## Description
Provides a first in-first out (FIFO) collection with a limit.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph EasyExtensions.Collections
  EasyExtensions.Collections.LimitedQueue_1[[LimitedQueue< T >]]

  end
  subgraph System.Collections.Generic
System.Collections.Generic.Queue_1[[Queue]]
  end
System.Collections.Generic.Queue_1 --> EasyExtensions.Collections.LimitedQueue_1
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `void` | [`Enqueue`](#enqueue)(`T` item) |

## Details
### Summary
Provides a first in-first out (FIFO) collection with a limit.

### Generic types
| Type | Description | Constraints |
| --- | --- | --- |
| `T` | The type of the elements contained in the queue. |  |

### Inheritance
 - `Queue`&lt;`T`&gt;

### Constructors
#### LimitedQueue [1/3]
```csharp
public LimitedQueue(int limit)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `int` | limit | Queue limit. |

##### Summary
Creates a new instance of the [LimitedQueue&lt;T&gt;](easyextensionscollections-LimitedQueueT) class with the specified limit.

#### LimitedQueue [2/3]
```csharp
public LimitedQueue(int limit, IEnumerable<T> collection)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `int` | limit |   |
| `IEnumerable`&lt;`T`&gt; | collection |   |

#### LimitedQueue [3/3]
```csharp
public LimitedQueue(int limit, int capacity)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `int` | limit | Queue limit. |
| `int` | capacity | The initial number of elements that the [LimitedQueue&lt;T&gt;](easyextensionscollections-LimitedQueueT) can contain. |

##### Summary
Creates a new instance of the [LimitedQueue&lt;T&gt;](easyextensionscollections-LimitedQueueT) class with the specified limit and capacity.

### Methods
#### Enqueue
```csharp
public void Enqueue(T item)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `T` | item |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
