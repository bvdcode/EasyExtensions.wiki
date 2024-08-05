# ServiceCollectionExtensions `Public class`

## Description
IServiceCollection extensions.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph EasyExtensions.AspNetCore
  EasyExtensions.AspNetCore.ServiceCollectionExtensions[[ServiceCollectionExtensions]]
  end
```

## Members
### Methods
#### Public Static methods
| Returns | Name |
| --- | --- |
| `IServiceCollection` | [`AddCpuUsageService`](#addcpuusageservice)(`IServiceCollection` services)<br>Adds [CpuUsageService](./easyextensionsservices-CpuUsageService) to the IServiceCollection . |
| `IServiceCollection` | [`AddExceptionHandler`](#addexceptionhandler)(`IServiceCollection` services)<br>Adds exception handler for EasyExtensions.EntityFrameworkCore.Exceptions to the IServiceCollection . |
| `IServiceCollection` | [`AddTypesOfInterface`](#addtypesofinterface)(`IServiceCollection` services, `ServiceLifetime` serviceLifetime) |

## Details
### Summary
IServiceCollection extensions.

### Methods
#### AddExceptionHandler
```csharp
public static IServiceCollection AddExceptionHandler(IServiceCollection services)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `IServiceCollection` | services | The IServiceCollection instance. |

##### Summary
Adds exception handler for EasyExtensions.EntityFrameworkCore.Exceptions to the IServiceCollection .

##### Returns
Current IServiceCollection instance.

#### AddCpuUsageService
```csharp
public static IServiceCollection AddCpuUsageService(IServiceCollection services)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `IServiceCollection` | services | Current IServiceCollection instance. |

##### Summary
Adds [CpuUsageService](./easyextensionsservices-CpuUsageService) to the IServiceCollection .

##### Returns
Current IServiceCollection instance.

#### AddTypesOfInterface
```csharp
public static IServiceCollection AddTypesOfInterface<TInterface>(IServiceCollection services, ServiceLifetime serviceLifetime)
where TInterface : 
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `IServiceCollection` | services |   |
| `ServiceLifetime` | serviceLifetime |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
