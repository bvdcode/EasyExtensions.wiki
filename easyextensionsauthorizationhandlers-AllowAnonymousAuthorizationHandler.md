# AllowAnonymousAuthorizationHandler `Public class`

## Description
This authorization handler will bypass all requirements

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph EasyExtensions.Authorization.Handlers
  EasyExtensions.Authorization.Handlers.AllowAnonymousAuthorizationHandler[[AllowAnonymousAuthorizationHandler]]
  end
  subgraph Microsoft.AspNetCore.Authorization
Microsoft.AspNetCore.Authorization.IAuthorizationHandler[[IAuthorizationHandler]]
  end
Microsoft.AspNetCore.Authorization.IAuthorizationHandler --> EasyExtensions.Authorization.Handlers.AllowAnonymousAuthorizationHandler
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `Task` | [`HandleAsync`](#handleasync)(`AuthorizationHandlerContext` context)<br>IAuthorizationHandler contract. |

## Details
### Summary
This authorization handler will bypass all requirements

### Inheritance
 - `IAuthorizationHandler`

### Constructors
#### AllowAnonymousAuthorizationHandler
```csharp
public AllowAnonymousAuthorizationHandler()
```

### Methods
#### HandleAsync
```csharp
public virtual Task HandleAsync(AuthorizationHandlerContext context)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `AuthorizationHandlerContext` | context |  |

##### Summary
IAuthorizationHandler contract.

##### Returns


*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
