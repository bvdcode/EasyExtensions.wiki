# MathExtensions `Public class`

## Description
Numeric fast extensions with basic Math methods.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph EasyExtensions
  EasyExtensions.MathExtensions[[MathExtensions]]
  end
```

## Members
### Methods
#### Public Static methods
| Returns | Name |
| --- | --- |
| `int` | [`Pow`](#pow)(`int` number, `int` exponent)<br>Pow specified foundation to exponent. |

## Details
### Summary
Numeric fast extensions with basic Math methods.

### Methods
#### Pow
```csharp
public static int Pow(int number, int exponent)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `int` | number | Foundation. |
| `int` | exponent | Exponent of pow. |

##### Summary
Pow specified foundation to exponent.

##### Returns
Calculation result.

##### Exceptions
| Name | Description |
| --- | --- |
| OverflowException | Throws when calculation result is too big. |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
