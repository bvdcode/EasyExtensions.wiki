# BaseUser `Public class`

## Description
Base model for user.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph EasyExtensions.EntityFrameworkCore.Abstractions
  EasyExtensions.EntityFrameworkCore.Abstractions.BaseUser[[BaseUser]]
  class EasyExtensions.EntityFrameworkCore.Abstractions.BaseUser abstractStyle;
  EasyExtensions.EntityFrameworkCore.Abstractions.BaseEntity[[BaseEntity]]
  class EasyExtensions.EntityFrameworkCore.Abstractions.BaseEntity abstractStyle;
  end
EasyExtensions.EntityFrameworkCore.Abstractions.BaseEntity --> EasyExtensions.EntityFrameworkCore.Abstractions.BaseUser
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `string` | [`Email`](#email)<br>User email. | `get, set` |
| `string` | [`Name`](#name)<br>User name. | `get, set` |
| `string` | [`Password`](#password)<br>User password or hash. | `get, set` |

## Details
### Summary
Base model for user.

### Inheritance
 - [
`BaseEntity`
](./easyextensionsentityframeworkcoreabstractions-BaseEntity)

### Constructors
#### BaseUser
```csharp
protected BaseUser()
```

### Properties
#### Name
```csharp
public string Name { get; set; }
```
##### Summary
User name.

#### Email
```csharp
public string Email { get; set; }
```
##### Summary
User email.

#### Password
```csharp
public string Password { get; set; }
```
##### Summary
User password or hash.

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
