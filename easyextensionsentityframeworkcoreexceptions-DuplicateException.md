# DuplicateException `Public class`

## Description
Duplicate exception.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph EasyExtensions.EntityFrameworkCore.Exceptions
  EasyExtensions.EntityFrameworkCore.Exceptions.DuplicateException[[DuplicateException]]
  EasyExtensions.EntityFrameworkCore.Exceptions.WebApiException[[WebApiException]]
  end
EasyExtensions.EntityFrameworkCore.Exceptions.WebApiException --> EasyExtensions.EntityFrameworkCore.Exceptions.DuplicateException
```

## Details
### Summary
Duplicate exception.

### Inheritance
 - [
`WebApiException`
](./easyextensionsentityframeworkcoreexceptions-WebApiException)

### Constructors
#### DuplicateException
```csharp
public DuplicateException(string objectName)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | objectName | Object name. |

##### Summary
Duplicate exception.

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
