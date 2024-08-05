# ServiceCollectionExtensions `Public class`

## Description
IServiceCollection extensions.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph EasyExtensions.EntityFrameworkCore.Extensions
  EasyExtensions.EntityFrameworkCore.Extensions.ServiceCollectionExtensions[[ServiceCollectionExtensions]]
  end
```

## Members
### Methods
#### Public Static methods
| Returns | Name |
| --- | --- |
| `IServiceCollection` | [`AddDbContext`](#adddbcontext)(`IServiceCollection` services, `IConfigurationRoot` configuration, `int` maxPoolSize, `int` timeout_s) |
| `IServiceCollection` | [`AddGridifyMappers`](#addgridifymappers)(`IServiceCollection` services)<br>Sets up Gridify. |

## Details
### Summary
IServiceCollection extensions.

### Methods
#### AddGridifyMappers
```csharp
public static IServiceCollection AddGridifyMappers(IServiceCollection services)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `IServiceCollection` | services |   |

##### Summary
Sets up Gridify.

#### AddDbContext
```csharp
public static IServiceCollection AddDbContext<TContext>(IServiceCollection services, IConfigurationRoot configuration, int maxPoolSize, int timeout_s)
where TContext : DbContext
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `IServiceCollection` | services |   |
| `IConfigurationRoot` | configuration |   |
| `int` | maxPoolSize |   |
| `int` | timeout_s |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
