# DateTimeExtensions `Public class`

## Description
DateTime extensions.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph EasyExtensions
  EasyExtensions.DateTimeExtensions[[DateTimeExtensions]]
  end
```

## Members
### Methods
#### Public Static methods
| Returns | Name |
| --- | --- |
| `DateTime` | [`DropMilliseconds`](#dropmilliseconds-12)(`...`)<br>Remove milliseconds from DateTime . |
| `Nullable`&lt;`DateTime`&gt; | [`ToNullable`](#tonullable)(`DateTime` value)<br>Convert datetime value to nullable datetime type. |
| `DateTime` | [`ToUniversalTimeWithoutOffset`](#touniversaltimewithoutoffset)(`DateTime` value)<br>Create new datetime with same values but DateTimeKind.Utc . |

## Details
### Summary
DateTime extensions.

### Methods
#### DropMilliseconds [1/2]
```csharp
public static DateTime DropMilliseconds(DateTime value)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `DateTime` | value |   |

##### Summary
Remove milliseconds from DateTime .

##### Returns
DateTime without milliseconds.

#### DropMilliseconds [2/2]
```csharp
public static DateTimeOffset DropMilliseconds(DateTimeOffset value)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `DateTimeOffset` | value |   |

##### Summary
Remove milliseconds from DateTime .

##### Returns
DateTime without milliseconds.

#### ToUniversalTimeWithoutOffset
```csharp
public static DateTime ToUniversalTimeWithoutOffset(DateTime value)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `DateTime` | value |   |

##### Summary
Create new datetime with same values but DateTimeKind.Utc .

##### Returns
New datetime.

#### ToNullable
```csharp
public static Nullable<DateTime> ToNullable(DateTime value)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `DateTime` | value |   |

##### Summary
Convert datetime value to nullable datetime type.

##### Returns
Wrapped datetime value.

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
