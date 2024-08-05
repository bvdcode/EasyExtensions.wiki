# ClaimBuilder `Public class`

## Description
Claim builder.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph EasyExtensions.Authorization.Builders
  EasyExtensions.Authorization.Builders.ClaimBuilder[[ClaimBuilder]]
  end
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| [`ClaimBuilder`](easyextensionsauthorizationbuilders-ClaimBuilder) | [`Add`](#add-12)(`...`)<br>Adds a claim to the builder. |
| [`ClaimBuilder`](easyextensionsauthorizationbuilders-ClaimBuilder) | [`AddRange`](#addrange)(`IEnumerable`&lt;`Claim`&gt; claims) |
| `Claim``[]` | [`Build`](#build)()<br>Builds the claims. |

## Details
### Summary
Claim builder.

### Constructors
#### ClaimBuilder
```csharp
public ClaimBuilder()
```

### Methods
#### Add [1/2]
```csharp
public ClaimBuilder Add(string type, string value)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | type | Claim type. |
| `string` | value | Claim value. |

##### Summary
Adds a claim to the builder.

##### Returns
Current [ClaimBuilder](easyextensionsauthorizationbuilders-ClaimBuilder) instance.

##### Exceptions
| Name | Description |
| --- | --- |
| ArgumentException | When `type` or `value` is null or empty. |

#### Add [2/2]
```csharp
public ClaimBuilder Add(Claim claim)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Claim` | claim | Claim to add. |

##### Summary
Adds a claim to the builder.

##### Returns
Current [ClaimBuilder](easyextensionsauthorizationbuilders-ClaimBuilder) instance.

##### Exceptions
| Name | Description |
| --- | --- |
| ArgumentNullException | When `claim` is null or Claim.Type or Claim.Value is empty. |

#### AddRange
```csharp
public ClaimBuilder AddRange(IEnumerable<Claim> claims)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `IEnumerable`&lt;`Claim`&gt; | claims |   |

#### Build
```csharp
public Claim Build()
```
##### Summary
Builds the claims.

##### Returns
Array of claims.

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
