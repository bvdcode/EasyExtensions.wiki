# ExceptionExtensions `Public class`

## Description
Exception extensions.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph EasyExtensions
  EasyExtensions.ExceptionExtensions[[ExceptionExtensions]]
  end
```

## Members
### Methods
#### Public Static methods
| Returns | Name |
| --- | --- |
| `string` | [`ToStringWithInner`](#tostringwithinner)(`Exception` exception)<br>Create string with error message from all inner exceptions if exists. |

## Details
### Summary
Exception extensions.

### Methods
#### ToStringWithInner
```csharp
public static string ToStringWithInner(Exception exception)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Exception` | exception |   |

##### Summary
Create string with error message from all inner exceptions if exists.

##### Returns
Error message.

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
