# DateTimeHelpers `Public class`

## Description
DateTime helpers.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph EasyExtensions.Helpers
  EasyExtensions.Helpers.DateTimeHelpers[[DateTimeHelpers]]
  end
```

## Members
### Methods
#### Public Static methods
| Returns | Name |
| --- | --- |
| `DateTime` | [`ParseDateTime`](#parsedatetime)(`string` datetime)<br>Parse DateTime from JSON format ISO 8601. |
| `DateTimeOffset` | [`ParseDateTimeOffset`](#parsedatetimeoffset)(`string` datetime)<br>Parse DateTimeOffset from JSON format ISO 8601. |

## Details
### Summary
DateTime helpers.

### Methods
#### ParseDateTime
```csharp
public static DateTime ParseDateTime(string datetime)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | datetime |   |

##### Summary
Parse DateTime from JSON format ISO 8601.

##### Returns
Parsed datetime with UTC kind.

##### Exceptions
| Name | Description |
| --- | --- |
| ArgumentException |  |
| FormatException |  |
| NotSupportedException |  |

#### ParseDateTimeOffset
```csharp
public static DateTimeOffset ParseDateTimeOffset(string datetime)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | datetime |   |

##### Summary
Parse DateTimeOffset from JSON format ISO 8601.

##### Returns
Parsed datetime offset.

##### Exceptions
| Name | Description |
| --- | --- |
| ArgumentException |  |
| FormatException |  |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
