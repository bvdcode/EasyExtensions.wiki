# ServiceCollectionExtensions `Public class`

## Description
IServiceCollection extensions.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph EasyExtensions.Quartz
  EasyExtensions.Quartz.ServiceCollectionExtensions[[ServiceCollectionExtensions]]
  end
```

## Members
### Methods
#### Public Static methods
| Returns | Name |
| --- | --- |
| `IServiceCollection` | [`AddQuartzJobs`](#addquartzjobs)(`IServiceCollection` services)<br>Adds Quartz jobs with [JobTriggerAttribute](./easyextensionsquartzattributes-JobTriggerAttribute) to the IServiceCollection . |

## Details
### Summary
IServiceCollection extensions.

### Methods
#### AddQuartzJobs
```csharp
public static IServiceCollection AddQuartzJobs(IServiceCollection services)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `IServiceCollection` | services | IServiceCollection instance. |

##### Summary
Adds Quartz jobs with [JobTriggerAttribute](./easyextensionsquartzattributes-JobTriggerAttribute) to the IServiceCollection .

##### Returns
Current IServiceCollection instance.

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
