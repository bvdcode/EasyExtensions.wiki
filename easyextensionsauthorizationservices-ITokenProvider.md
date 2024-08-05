# ITokenProvider `Public interface`

## Description
Provides token creation with claims.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph EasyExtensions.Authorization.Services
  EasyExtensions.Authorization.Services.ITokenProvider[[ITokenProvider]]
  class EasyExtensions.Authorization.Services.ITokenProvider interfaceStyle;
  end
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `string` | [`CreateToken`](#createtoken-12)(`...`) |

## Details
### Summary
Provides token creation with claims.

### Methods
#### CreateToken [1/2]
```csharp
public string CreateToken(Func<ClaimBuilder, ClaimBuilder> claimBuilder)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Func`&lt;[`ClaimBuilder`](./easyextensionsauthorizationbuilders-ClaimBuilder), [`ClaimBuilder`](./easyextensionsauthorizationbuilders-ClaimBuilder)&gt; | claimBuilder |   |

#### CreateToken [2/2]
```csharp
public string CreateToken(IClaimProvider claimProvider)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`IClaimProvider`](./easyextensionsauthorizationabstractions-IClaimProvider) | claimProvider | Claim provider. |

##### Summary
Creates a token with claims.

##### Returns
Token.

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
