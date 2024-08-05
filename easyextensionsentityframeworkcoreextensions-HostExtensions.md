# HostExtensions `Public class`

## Description
IHost extensions.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph EasyExtensions.EntityFrameworkCore.Extensions
  EasyExtensions.EntityFrameworkCore.Extensions.HostExtensions[[HostExtensions]]
  end
```

## Members
### Methods
#### Public Static methods
| Returns | Name |
| --- | --- |
| `IHost` | [`ApplyMigrations`](#applymigrations)(`IHost` host) |

## Details
### Summary
IHost extensions.

### Methods
#### ApplyMigrations
```csharp
public static IHost ApplyMigrations<TContext>(IHost host)
where TContext : DbContext
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `IHost` | host |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
