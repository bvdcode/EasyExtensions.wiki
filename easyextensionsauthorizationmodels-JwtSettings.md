# JwtSettings `Internal class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph EasyExtensions.Authorization.Models
  EasyExtensions.Authorization.Models.JwtSettings[[JwtSettings]]
  end
```

## Members
### Properties
#### Internal  properties
| Type | Name | Methods |
| --- | --- | --- |
| `string` | [`Audience`](#audience) | `get, set` |
| `string` | [`Issuer`](#issuer) | `get, set` |
| `string` | [`Key`](#key) | `get, set` |
| `Nullable`&lt;`int`&gt; | [`LifetimeMinutes`](#lifetimeminutes) | `get, set` |

## Details
### Constructors
#### JwtSettings
```csharp
public JwtSettings()
```

### Properties
#### LifetimeMinutes
```csharp
internal Nullable<int> LifetimeMinutes { get; set; }
```

#### Key
```csharp
internal string Key { get; set; }
```

#### Issuer
```csharp
internal string Issuer { get; set; }
```

#### Audience
```csharp
internal string Audience { get; set; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
