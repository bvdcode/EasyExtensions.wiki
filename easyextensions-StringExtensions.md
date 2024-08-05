# StringExtensions `Public class`

## Description
String extensions.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph EasyExtensions
  EasyExtensions.StringExtensions[[StringExtensions]]
  end
```

## Members
### Methods
#### Public Static methods
| Returns | Name |
| --- | --- |
| `long` | [`ReadOnlyNumbers`](#readonlynumbers)(`string` str)<br>Read only numbers from specified string. |
| `string` | [`SHA512`](#sha512)(`string` str)<br>Create SHA512 hash of specified text string. |
| `string` | [`ToLowerFirstLetter`](#tolowerfirstletter)(`string` text)<br>Make first letter as lower case. If text is null or whitespace - returns String.Empty |
| `string` | [`ToUpperFirstLetter`](#toupperfirstletter)(`string` text)<br>Make first letter as upper case. If text is null or whitespace - returns String.Empty |

## Details
### Summary
String extensions.

### Methods
#### ToLowerFirstLetter
```csharp
public static string ToLowerFirstLetter(string text)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | text |   |

##### Summary
Make first letter as lower case. If text is null or whitespace - returns String.Empty

##### Returns
Text with lower case first letter.

#### ToUpperFirstLetter
```csharp
public static string ToUpperFirstLetter(string text)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | text |   |

##### Summary
Make first letter as upper case. If text is null or whitespace - returns String.Empty

##### Returns
Text with upper case first letter.

#### SHA512
```csharp
public static string SHA512(string str)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | str |   |

##### Summary
Create SHA512 hash of specified text string.

##### Returns
SHA512 hash.

#### ReadOnlyNumbers
```csharp
public static long ReadOnlyNumbers(string str)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | str |   |

##### Summary
Read only numbers from specified string.

##### Returns
Parsed number, or -1 by default.

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
