# IDeletableEntity `Public interface`

## Description
Interface for deletable entity.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph EasyExtensions.EntityFrameworkCore.Database.Abstractions
  EasyExtensions.EntityFrameworkCore.Database.Abstractions.IDeletableEntity[[IDeletableEntity]]
  class EasyExtensions.EntityFrameworkCore.Database.Abstractions.IDeletableEntity interfaceStyle;
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `Nullable`&lt;`DateTime`&gt; | [`DeletedAtUtc`](#deletedatutc)<br>When entity was deleted. | `get, set` |

### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `void` | [`Delete`](#delete)()<br>Calling this method must sets [IDeletableEntity](easyextensionsentityframeworkcoredatabaseabstractions-IDeletableEntity).[DeletedAtUtc](#deletedatutc) to DateTime.UtcNow . |

## Details
### Summary
Interface for deletable entity.

### Methods
#### Delete
```csharp
public void Delete()
```
##### Summary
Calling this method must sets [IDeletableEntity](easyextensionsentityframeworkcoredatabaseabstractions-IDeletableEntity).[DeletedAtUtc](#deletedatutc) to DateTime.UtcNow .

### Properties
#### DeletedAtUtc
```csharp
public Nullable<DateTime> DeletedAtUtc { get; set; }
```
##### Summary
When entity was deleted.

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
