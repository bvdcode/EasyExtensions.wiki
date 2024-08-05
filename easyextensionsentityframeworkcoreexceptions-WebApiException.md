# WebApiException `Public class`

## Description
Base web api exception.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph EasyExtensions.EntityFrameworkCore.Exceptions
  EasyExtensions.EntityFrameworkCore.Exceptions.WebApiException[[WebApiException]]
  end
  subgraph EasyExtensions.Abstractions
  EasyExtensions.Abstractions.IHttpError[[IHttpError]]
  class EasyExtensions.Abstractions.IHttpError interfaceStyle;
  end
  subgraph System
System.Exception[[Exception]]
  end
EasyExtensions.Abstractions.IHttpError --> EasyExtensions.EntityFrameworkCore.Exceptions.WebApiException
System.Exception --> EasyExtensions.EntityFrameworkCore.Exceptions.WebApiException
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `string` | [`ObjectName`](#objectname)<br>Object name. | `get` |
| `HttpStatusCode` | [`StatusCode`](#statuscode)<br>HTTP status code. | `get` |

### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| [`ErrorModel`](./easyextensionsmodels-ErrorModel) | [`GetErrorModel`](#geterrormodel)()<br>Get error model. |

## Details
### Summary
Base web api exception.

### Inheritance
 - [
`IHttpError`
](./easyextensionsabstractions-IHttpError)
 - `Exception`

### Constructors
#### WebApiException
```csharp
public WebApiException(HttpStatusCode statusCode, string objectName, string message)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `HttpStatusCode` | statusCode | HTTP status code. |
| `string` | objectName | Object name. |
| `string` | message | Exception message. |

##### Summary
Base web api exception.

### Methods
#### GetErrorModel
```csharp
public virtual ErrorModel GetErrorModel()
```
##### Summary
Get error model.

##### Returns
Error model.

### Properties
#### StatusCode
```csharp
public virtual HttpStatusCode StatusCode { get; }
```
##### Summary
HTTP status code.

#### ObjectName
```csharp
public string ObjectName { get; }
```
##### Summary
Object name.

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
