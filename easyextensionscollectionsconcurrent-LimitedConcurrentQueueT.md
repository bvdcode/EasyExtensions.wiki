# LimitedConcurrentQueue&lt;T&gt; `Public class`

## Description
Provides a thread-safe first in-first out (FIFO) collection with a limit.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph EasyExtensions.Collections.Concurrent
  EasyExtensions.Collections.Concurrent.LimitedConcurrentQueue_1[[LimitedConcurrentQueue< T >]]

  end
  subgraph System.Collections.Concurrent
System.Collections.Concurrent.ConcurrentQueue_1[[ConcurrentQueue]]
  end
System.Collections.Concurrent.ConcurrentQueue_1 --> EasyExtensions.Collections.Concurrent.LimitedConcurrentQueue_1
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `void` | [`Enqueue`](#enqueue)(`T` item) |

## Details
### Summary
Provides a thread-safe first in-first out (FIFO) collection with a limit.

### Generic types
| Type | Description | Constraints |
| --- | --- | --- |
| `T` | The type of the elements contained in the queue. |  |

### Inheritance
 - `ConcurrentQueue`&lt;`T`&gt;

### Constructors
#### LimitedConcurrentQueue [1/2]
```csharp
public LimitedConcurrentQueue(int limit)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `int` | limit | Queue limit. |

##### Summary
Creates a new instance of the [LimitedConcurrentQueue&lt;T&gt;](easyextensionscollectionsconcurrent-LimitedConcurrentQueueT) class with the specified limit.

#### LimitedConcurrentQueue [2/2]
```csharp
public LimitedConcurrentQueue(int limit, IEnumerable<T> collection)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `int` | limit |   |
| `IEnumerable`&lt;`T`&gt; | collection |   |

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
