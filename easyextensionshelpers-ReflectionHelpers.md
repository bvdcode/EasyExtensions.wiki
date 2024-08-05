# ReflectionHelpers `Public class`

## Description
Reflection helpers.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph EasyExtensions.Helpers
  EasyExtensions.Helpers.ReflectionHelpers[[ReflectionHelpers]]
  end
```

## Members
### Methods
#### Public Static methods
| Returns | Name |
| --- | --- |
| `void` | [`CopyMatchingProperties`](#copymatchingproperties)(`object` source, `object` destination)<br>Copy matching properties from source to destination. |
| `IEnumerable`&lt;`Type`&gt; | [`GetTypesOfInterface`](#gettypesofinterface)() |

## Details
### Summary
Reflection helpers.

### Methods
#### GetTypesOfInterface
```csharp
public static IEnumerable<Type> GetTypesOfInterface<TInterface>()
where TInterface : 
```

#### CopyMatchingProperties
```csharp
public static void CopyMatchingProperties(object source, object destination)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `object` | source | Source object. |
| `object` | destination | Destination object. |

##### Summary
Copy matching properties from source to destination.

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
