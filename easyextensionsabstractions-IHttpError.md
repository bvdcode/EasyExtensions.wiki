# IHttpError `Public interface`

## Description
Interface for HTTP error.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph EasyExtensions.Abstractions
  EasyExtensions.Abstractions.IHttpError[[IHttpError]]
  class EasyExtensions.Abstractions.IHttpError interfaceStyle;
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `HttpStatusCode` | [`StatusCode`](#statuscode)<br>Gets status code. | `get` |

### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| [`ErrorModel`](./easyextensionsmodels-ErrorModel) | [`GetErrorModel`](#geterrormodel)()<br>Gets error model. |

## Details
### Summary
Interface for HTTP error.

### Methods
#### GetErrorModel
```csharp
public ErrorModel GetErrorModel()
```
##### Summary
Gets error model.

##### Returns
Error model.

### Properties
#### StatusCode
```csharp
public HttpStatusCode StatusCode { get; }
```
##### Summary
Gets status code.

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
