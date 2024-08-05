# WebHostBuilderExtensions `Public class`

## Description
IWebHostBuilder extensions.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph EasyExtensions.Sentry.Extensions
  EasyExtensions.Sentry.Extensions.WebHostBuilderExtensions[[WebHostBuilderExtensions]]
  end
```

## Members
### Methods
#### Public Static methods
| Returns | Name |
| --- | --- |
| `IWebHostBuilder` | [`UseSentryWithUserCapturing`](#usesentrywithusercapturing)(`IWebHostBuilder` builder, `string` dsn, `bool` forceUseInDevelopment)<br>Use Sentry integration with specified DSN. |

## Details
### Summary
IWebHostBuilder extensions.

### Methods
#### UseSentryWithUserCapturing
```csharp
public static IWebHostBuilder UseSentryWithUserCapturing(IWebHostBuilder builder, string dsn, bool forceUseInDevelopment)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `IWebHostBuilder` | builder | Current IWebHostBuilder instance. |
| `string` | dsn | Sentry DSN. |
| `bool` | forceUseInDevelopment | Force use in development environment. |

##### Summary
Use Sentry integration with specified DSN.

##### Returns
Current IWebHostBuilder instance.

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
