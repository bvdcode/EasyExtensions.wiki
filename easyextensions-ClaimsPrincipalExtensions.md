# ClaimsPrincipalExtensions `Public class`

## Description
ClaimsPrincipal extensions.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph EasyExtensions
  EasyExtensions.ClaimsPrincipalExtensions[[ClaimsPrincipalExtensions]]
  end
```

## Members
### Methods
#### Public Static methods
| Returns | Name |
| --- | --- |
| `int` | [`GetId`](#getid)(`ClaimsPrincipal` user)<br>Get user id. |
| `IEnumerable`&lt;`string`&gt; | [`GetRoles`](#getroles)(`ClaimsPrincipal` user, `string` rolePrefix)<br>Get user roles. |
| `int` | [`TryGetId`](#trygetid)(`ClaimsPrincipal` user)<br>Try get user id. |

## Details
### Summary
ClaimsPrincipal extensions.

### Methods
#### GetId
```csharp
public static int GetId(ClaimsPrincipal user)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `ClaimsPrincipal` | user | User instance. |

##### Summary
Get user id.

##### Returns
User id.

##### Exceptions
| Name | Description |
| --- | --- |
| KeyNotFoundException | Throws when claim not found. |

#### TryGetId
```csharp
public static int TryGetId(ClaimsPrincipal user)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `ClaimsPrincipal` | user | User instance. |

##### Summary
Try get user id.

##### Returns
User id, or 0 if not found.

#### GetRoles
```csharp
public static IEnumerable<string> GetRoles(ClaimsPrincipal user, string rolePrefix)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `ClaimsPrincipal` | user | User instance. |
| `string` | rolePrefix | Role prefix, for example: "user-group-" prefix returns group like "user-group-admins" |

##### Summary
Get user roles.

##### Returns
User roles.

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
