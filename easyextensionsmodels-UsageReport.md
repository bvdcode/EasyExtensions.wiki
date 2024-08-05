# UsageReport `Public class`

## Description
Usage report.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph EasyExtensions.Models
  EasyExtensions.Models.UsageReport[[UsageReport]]
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `double` | [`CpuUsage`](#cpuusage)<br>CPU usage from 0 to 1. | `get, set` |
| `TimeSpan` | [`Uptime`](#uptime)<br>Server uptime. | `get, set` |

## Details
### Summary
Usage report.

### Constructors
#### UsageReport
```csharp
public UsageReport()
```

### Properties
#### Uptime
```csharp
public TimeSpan Uptime { get; set; }
```
##### Summary
Server uptime.

#### CpuUsage
```csharp
public double CpuUsage { get; set; }
```
##### Summary
CPU usage from 0 to 1.

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
