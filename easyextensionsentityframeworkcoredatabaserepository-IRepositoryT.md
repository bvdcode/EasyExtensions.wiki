# IRepository&lt; TItem&gt; `Public interface`

## Description
Represents a generic repository interface for accessing and manipulating entities of type TItem.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph EasyExtensions.EntityFrameworkCore.Abstractions
  EasyExtensions.EntityFrameworkCore.Abstractions.BaseEntity[[BaseEntity]]
  class EasyExtensions.EntityFrameworkCore.Abstractions.BaseEntity abstractStyle;
  end
  subgraph EasyExtensions.EntityFrameworkCore.Database.Repository
  EasyExtensions.EntityFrameworkCore.Database.Repository.IRepository_1[[IRepository< TItem >]]
  class EasyExtensions.EntityFrameworkCore.Database.Repository.IRepository_1 interfaceStyle;
  EasyExtensions.EntityFrameworkCore.Database.Repository.IRepository_1TItem((TItem));
  EasyExtensions.EntityFrameworkCore.Database.Repository.IRepository_1 -- where --o EasyExtensions.EntityFrameworkCore.Database.Repository.IRepository_1TItem
EasyExtensions.EntityFrameworkCore.Abstractions.BaseEntity --> EasyExtensions.EntityFrameworkCore.Database.Repository.IRepository_1TItem

  EasyExtensions.EntityFrameworkCore.Database.Repository.IRepository[[IRepository]]
  class EasyExtensions.EntityFrameworkCore.Database.Repository.IRepository interfaceStyle;
  end
EasyExtensions.EntityFrameworkCore.Database.Repository.IRepository --> EasyExtensions.EntityFrameworkCore.Database.Repository.IRepository_1
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `Task`&lt;`TItem`&gt; | [`CreateAsync`](#createasync)(`TItem` item) |
| `Task`&lt;`bool`&gt; | [`DeleteAsync`](#deleteasync)(`TItem` item) |
| `Task`&lt;`int`&gt; | [`DeleteRangeAsync`](#deleterangeasync)(`IEnumerable`&lt;`TItem`&gt; items) |
| `Task`&lt;`Paging`&lt;`TItem`&gt;&gt; | [`FilterAsync`](#filterasync-12)(`...`)<br>Filters and paginates the entities asynchronously based on the specified query. |
| `Task`&lt;`IEnumerable`&lt;`TItem`&gt;&gt; | [`FindAsync`](#findasync)(`Expression`&lt;`Func`&lt;`TItem`, `bool`&gt;&gt; predicate) |
| `Task`&lt;`TItem`&gt; | [`GetByIdAsync`](#getbyidasync)(`int` id)<br>Retrieves an entity by its ID asynchronously. |
| `Task`&lt;`IList`&lt;`TItem`&gt;&gt; | [`ListAsync`](#listasync-12)(`...`) |
| `IQueryable`&lt;`TItem`&gt; | [`Query`](#query)()<br>Returns an IQueryable&lt;ModularDoc.Elements.Markdown.TextElement&gt; of entities. |
| `Task`&lt;`TItem`&gt; | [`UpdateAsync`](#updateasync)(`TItem` item) |

## Details
### Summary
Represents a generic repository interface for accessing and manipulating entities of type TItem.

### Generic types
| Type | Description | Constraints |
| --- | --- | --- |
| `TItem` | The type of entity. | [`BaseEntity`](./easyextensionsentityframeworkcoreabstractions-BaseEntity) |

### Inheritance
 - [
`IRepository`
](./easyextensionsentityframeworkcoredatabaserepository-IRepository)

### Methods
#### GetByIdAsync
```csharp
public Task<TItem> GetByIdAsync(int id)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `int` | id | The ID of the entity. |

##### Summary
Retrieves an entity by its ID asynchronously.

##### Returns
A task that represents the asynchronous operation. The task result contains the entity with the specified ID.

#### CreateAsync
```csharp
public Task<TItem> CreateAsync(TItem item)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `TItem` | item |   |

#### DeleteAsync
```csharp
public Task<bool> DeleteAsync(TItem item)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `TItem` | item |   |

#### DeleteRangeAsync
```csharp
public Task<int> DeleteRangeAsync(IEnumerable<TItem> items)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `IEnumerable`&lt;`TItem`&gt; | items |   |

#### UpdateAsync
```csharp
public Task<TItem> UpdateAsync(TItem item)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `TItem` | item |   |

#### FilterAsync [1/2]
```csharp
public Task<Paging<TItem>> FilterAsync(IGridifyQuery query)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `IGridifyQuery` | query | The query parameters for filtering and pagination. |

##### Summary
Filters and paginates the entities asynchronously based on the specified query.

##### Returns
A task that represents the asynchronous operation. The task result contains the filtered and paginated entities.

#### FilterAsync [2/2]
```csharp
public Task<Paging<TItem>> FilterAsync(IGridifyQuery query, IGridifyMapper<TItem> mapper)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `IGridifyQuery` | query |   |
| `IGridifyMapper`&lt;`TItem`&gt; | mapper |   |

#### FindAsync
```csharp
public Task<IEnumerable<TItem>> FindAsync(Expression<Func<TItem, bool>> predicate)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Expression`&lt;`Func`&lt;`TItem`, `bool`&gt;&gt; | predicate |   |

#### ListAsync [1/2]
```csharp
public Task<IList<TItem>> ListAsync(Expression<Func<TItem, bool>> predicate)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Expression`&lt;`Func`&lt;`TItem`, `bool`&gt;&gt; | predicate |   |

#### ListAsync [2/2]
```csharp
public Task<IList<TItem>> ListAsync()
```
##### Summary
Gets all entities asynchronously.

##### Returns
A task that represents the asynchronous operation. The task result contains a collection of all entities.

#### Query
```csharp
public IQueryable<TItem> Query()
```
##### Summary
Returns an IQueryable&lt;ModularDoc.Elements.Markdown.TextElement&gt; of entities.

##### Returns
An IQueryable&lt;ModularDoc.Elements.Markdown.TextElement&gt; of entities.

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
