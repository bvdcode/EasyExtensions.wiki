# BaseEntity `Public class`

## Description
Base entity.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph EasyExtensions.EntityFrameworkCore.Abstractions
  EasyExtensions.EntityFrameworkCore.Abstractions.BaseEntity[[BaseEntity]]
  class EasyExtensions.EntityFrameworkCore.Abstractions.BaseEntity abstractStyle;
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `DateTime` | [`CreatedAtUtc`](#createdatutc)<br>Created at UTC. | `get, set` |
| `int` | [`Id`](#id)<br>Entity identifier. | `get, set` |
| `DateTime` | [`UpdatedAtUtc`](#updatedatutc)<br>Updated at UTC. | `get, set` |

### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `void` | [`Update`](#update)([`BaseEntity`](easyextensionsentityframeworkcoreabstractions-BaseEntity) entity)<br>Update entity method is calling in [BaseRepository&lt;TItem&gt;](./easyextensionsentityframeworkcoredatabaserepository-BaseRepositoryT).UpdateAsync(`0) .<br>            Do not call this method from overriden method. |

## Details
### Summary
Base entity.

### Constructors
#### BaseEntity
```csharp
protected BaseEntity()
```

### Methods
#### Update
```csharp
public virtual void Update(BaseEntity entity)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`BaseEntity`](easyextensionsentityframeworkcoreabstractions-BaseEntity) | entity | Entity to update. |

##### Summary
Update entity method is calling in [BaseRepository&lt;TItem&gt;](./easyextensionsentityframeworkcoredatabaserepository-BaseRepositoryT).UpdateAsync(`0) .
            Do not call this method from overriden method.

##### Exceptions
| Name | Description |
| --- | --- |
| NotImplementedException | Update method is not overriden in inherited class. |

### Properties
#### Id
```csharp
public int Id { get; set; }
```
##### Summary
Entity identifier.

#### CreatedAtUtc
```csharp
public DateTime CreatedAtUtc { get; set; }
```
##### Summary
Created at UTC.

#### UpdatedAtUtc
```csharp
public DateTime UpdatedAtUtc { get; set; }
```
##### Summary
Updated at UTC.

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
