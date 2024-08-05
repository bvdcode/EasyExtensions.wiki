# UserFactory `Public class`

## Description
Implementaion of IUserFactory with JWT payload parsing.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph EasyExtensions.Sentry.Factories
  EasyExtensions.Sentry.Factories.UserFactory[[UserFactory]]
  end
  subgraph Sentry.AspNetCore
Sentry.AspNetCore.IUserFactory[[IUserFactory]]
  end
Sentry.AspNetCore.IUserFactory --> EasyExtensions.Sentry.Factories.UserFactory
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `User` | [`Create`](#create)(`HttpContext` context)<br>Create User from JWT payload information. |

## Details
### Summary
Implementaion of IUserFactory with JWT payload parsing.

### Inheritance
 - `IUserFactory`

### Constructors
#### UserFactory
```csharp
public UserFactory()
```

### Methods
#### Create
```csharp
public virtual User Create(HttpContext context)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `HttpContext` | context | Current HttpContext instance. |

##### Summary
Create User from JWT payload information.

##### Returns
User instance.

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
