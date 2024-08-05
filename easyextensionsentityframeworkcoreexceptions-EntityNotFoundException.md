# EntityNotFoundException `Public class`

## Description
Entity not found exception.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph EasyExtensions.EntityFrameworkCore.Exceptions
  EasyExtensions.EntityFrameworkCore.Exceptions.EntityNotFoundException[[EntityNotFoundException]]
  EasyExtensions.EntityFrameworkCore.Exceptions.WebApiException[[WebApiException]]
  end
EasyExtensions.EntityFrameworkCore.Exceptions.WebApiException --> EasyExtensions.EntityFrameworkCore.Exceptions.EntityNotFoundException
```

## Details
### Summary
Entity not found exception.

### Inheritance
 - [
`WebApiException`
](./easyextensionsentityframeworkcoreexceptions-WebApiException)

### Constructors
#### EntityNotFoundException
```csharp
public EntityNotFoundException(string objectName)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | objectName | Object name. |

##### Summary
Entity not found exception.

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
