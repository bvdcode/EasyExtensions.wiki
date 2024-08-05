# StreamExtensions `Public class`

## Description
Stream extensions.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph EasyExtensions
  EasyExtensions.StreamExtensions[[StreamExtensions]]
  end
```

## Members
### Methods
#### Public Static methods
| Returns | Name |
| --- | --- |
| `byte``[]` | [`ReadToEnd`](#readtoend)(`Stream` stream)<br>Reads the bytes from the current stream and writes them to the byte array. |
| `Task`&lt;`byte``[]`&gt; | [`ReadToEndAsync`](#readtoendasync)(`Stream` stream)<br>Asynchronously reads the bytes from the current stream and writes them to the byte array. |
| `string` | [`SHA512`](#sha512)(`Stream` stream)<br>Calculate SHA512 hash of byte stream. |

## Details
### Summary
Stream extensions.

### Methods
#### ReadToEnd
```csharp
public static byte ReadToEnd(Stream stream)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Stream` | stream |   |

##### Summary
Reads the bytes from the current stream and writes them to the byte array.

##### Returns
Received byte array.

##### Exceptions
| Name | Description |
| --- | --- |
| IOException | An I/O error occurred. |
| ArgumentNullException | Destination is null. |
| ObjectDisposedException | Either the current stream or the destination stream is disposed. |
| NotSupportedException | The current stream does not support reading, or the destination stream does not support writing. |

#### ReadToEndAsync
```csharp
public static async Task<byte> ReadToEndAsync(Stream stream)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Stream` | stream |   |

##### Summary
Asynchronously reads the bytes from the current stream and writes them to the byte array.

##### Returns
Received byte array.

##### Exceptions
| Name | Description |
| --- | --- |
| ArgumentNullException | Destination is null. |
| ObjectDisposedException | Either the current stream or the destination stream is disposed. |
| NotSupportedException | The current stream does not support reading, or the destination stream does not support writing. |

#### SHA512
```csharp
public static string SHA512(Stream stream)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Stream` | stream | Data to calculate hash. |

##### Summary
Calculate SHA512 hash of byte stream.

##### Returns
SHA512 hash of byte stream.

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
