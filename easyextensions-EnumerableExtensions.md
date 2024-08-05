# EnumerableExtensions `Public class`

## Description
IEnumerable&lt;ModularDoc.Elements.Markdown.TextElement&gt; extensions."/&gt;

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph EasyExtensions
  EasyExtensions.EnumerableExtensions[[EnumerableExtensions]]
  end
```

## Members
### Methods
#### Public Static methods
| Returns | Name |
| --- | --- |
| `T` | [`Random`](#random)(`IEnumerable`&lt;`T`&gt; enumerable) |
| `IEnumerable`&lt;`T`&gt; | [`Shuffle`](#shuffle)(`IEnumerable`&lt;`T`&gt; source) |

## Details
### Summary
IEnumerable&lt;ModularDoc.Elements.Markdown.TextElement&gt; extensions."/&gt;

### Methods
#### Shuffle
```csharp
public static IEnumerable<T> Shuffle<T>(IEnumerable<T> source)
where T : 
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `IEnumerable`&lt;`T`&gt; | source |   |

#### Random
```csharp
public static T Random<T>(IEnumerable<T> enumerable)
where T : 
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `IEnumerable`&lt;`T`&gt; | enumerable |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
