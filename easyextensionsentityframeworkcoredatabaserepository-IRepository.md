# IRepository `Public interface`

## Description
Base repository interface for accessing and manipulating entities.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph EasyExtensions.EntityFrameworkCore.Database.Repository
  EasyExtensions.EntityFrameworkCore.Database.Repository.IRepository[[IRepository]]
  class EasyExtensions.EntityFrameworkCore.Database.Repository.IRepository interfaceStyle;
  end
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `Task`&lt;`int`&gt; | [`SaveChangesAsync`](#savechangesasync)()<br>Saves all changes made in the context to the underlying database asynchronously. |

## Details
### Summary
Base repository interface for accessing and manipulating entities.

### Methods
#### SaveChangesAsync
```csharp
public Task<int> SaveChangesAsync()
```
##### Summary
Saves all changes made in the context to the underlying database asynchronously.

##### Returns
A task that represents the asynchronous save operation. The task result contains the number of state entries written to the database.

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
