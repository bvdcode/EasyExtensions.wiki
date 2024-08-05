# IClaimProvider `Public interface`

## Description
Claim provider.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph EasyExtensions.Authorization.Abstractions
  EasyExtensions.Authorization.Abstractions.IClaimProvider[[IClaimProvider]]
  class EasyExtensions.Authorization.Abstractions.IClaimProvider interfaceStyle;
  end
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `IEnumerable`&lt;`Claim`&gt; | [`GetClaims`](#getclaims)()<br>Gets the claims. |

## Details
### Summary
Claim provider.

### Methods
#### GetClaims
```csharp
public IEnumerable<Claim> GetClaims()
```
##### Summary
Gets the claims.

##### Returns
Claims.

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
