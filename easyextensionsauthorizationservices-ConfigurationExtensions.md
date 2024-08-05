# ConfigurationExtensions `Internal class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph EasyExtensions.Authorization.Services
  EasyExtensions.Authorization.Services.ConfigurationExtensions[[ConfigurationExtensions]]
  end
```

## Members
### Methods
#### Internal Static methods
| Returns | Name |
| --- | --- |
| [`JwtSettings`](./easyextensionsauthorizationmodels-JwtSettings) | [`GetJwtSettings`](#getjwtsettings)(`IConfiguration` configuration) |

## Details
### Methods
#### GetJwtSettings
```csharp
internal static JwtSettings GetJwtSettings(IConfiguration configuration)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `IConfiguration` | configuration |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
