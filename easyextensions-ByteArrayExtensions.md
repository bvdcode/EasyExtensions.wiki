# ByteArrayExtensions `Public class`

## Description
ByteArrayExtensions

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph EasyExtensions
  EasyExtensions.ByteArrayExtensions[[ByteArrayExtensions]]
  end
```

## Members
### Methods
#### Public Static methods
| Returns | Name |
| --- | --- |
| `string` | [`SHA512`](#sha512)(`byte``[]` bytes)<br>Calculate SHA512 hash of byte array. |

## Details
### Summary
ByteArrayExtensions

### Methods
#### SHA512
```csharp
public static string SHA512(byte[] bytes)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `byte``[]` | bytes | Data to calculate hash. |

##### Summary
Calculate SHA512 hash of byte array.

##### Returns
SHA512 hash of byte array.

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
