# ErrorModel `Public class`

## Description
Error model.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph EasyExtensions.Models
  EasyExtensions.Models.ErrorModel[[ErrorModel]]
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `IDictionary`&lt;`string`, `string`&gt; | [`Errors`](#errors)<br>Error details. | `get, set` |
| `int` | [`Status`](#status)<br>Error status code. | `get, set` |
| `string` | [`Title`](#title)<br>Error title. | `get, set` |
| `string` | [`TraceId`](#traceid)<br>Trace ID. | `get, set` |
| `string` | [`Type`](#type)<br>URI of the error type. | `get, set` |

## Details
### Summary
Error model.

### Constructors
#### ErrorModel
```csharp
public ErrorModel()
```

### Properties
#### Type
```csharp
public string Type { get; set; }
```
##### Summary
URI of the error type.

#### Title
```csharp
public string Title { get; set; }
```
##### Summary
Error title.

#### Status
```csharp
public int Status { get; set; }
```
##### Summary
Error status code.

#### TraceId
```csharp
public string TraceId { get; set; }
```
##### Summary
Trace ID.

#### Errors
```csharp
public IDictionary<string, string> Errors { get; set; }
```
##### Summary
Error details.

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
