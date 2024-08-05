# JwtTokenProvider `Internal class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph EasyExtensions.Authorization.Services
  EasyExtensions.Authorization.Services.JwtTokenProvider[[JwtTokenProvider]]
  EasyExtensions.Authorization.Services.ITokenProvider[[ITokenProvider]]
  class EasyExtensions.Authorization.Services.ITokenProvider interfaceStyle;
  end
EasyExtensions.Authorization.Services.ITokenProvider --> EasyExtensions.Authorization.Services.JwtTokenProvider
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `string` | [`CreateToken`](#createtoken-12)(`...`) |

## Details
### Inheritance
 - [
`ITokenProvider`
](./easyextensionsauthorizationservices-ITokenProvider)

### Constructors
#### JwtTokenProvider
```csharp
public JwtTokenProvider(IConfiguration _configuration)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `IConfiguration` | _configuration |   |

### Methods
#### CreateToken [1/2]
```csharp
public virtual string CreateToken(IClaimProvider claimProvider)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`IClaimProvider`](./easyextensionsauthorizationabstractions-IClaimProvider) | claimProvider |   |

#### CreateToken [2/2]
```csharp
public virtual string CreateToken(Func<ClaimBuilder, ClaimBuilder> claimBuilder)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Func`&lt;[`ClaimBuilder`](./easyextensionsauthorizationbuilders-ClaimBuilder), [`ClaimBuilder`](./easyextensionsauthorizationbuilders-ClaimBuilder)&gt; | claimBuilder |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
