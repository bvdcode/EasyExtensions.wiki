# CpuUsageService `Public class`

## Description
CPU usage service.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph EasyExtensions.Services
  EasyExtensions.Services.CpuUsageService[[CpuUsageService]]
  end
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| [`UsageReport`](./easyextensionsmodels-UsageReport) | [`GetUsage`](#getusage)()<br>Gets the usage report. |

## Details
### Summary
CPU usage service.

### Constructors
#### CpuUsageService
```csharp
public CpuUsageService()
```
##### Summary
Creates a new instance of [CpuUsageService](easyextensionsservices-CpuUsageService) and starts the stopwatch.

### Methods
#### GetUsage
```csharp
public UsageReport GetUsage()
```
##### Summary
Gets the usage report.

##### Returns
Usage report.

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
