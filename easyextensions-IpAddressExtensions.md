# IpAddressExtensions `Public class`

## Description
IPAddress extensions.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph EasyExtensions
  EasyExtensions.IpAddressExtensions[[IpAddressExtensions]]
  end
```

## Members
### Methods
#### Public Static methods
| Returns | Name |
| --- | --- |
| `IPAddress` | [`GetBroadcast`](#getbroadcast-12)(`...`)<br>Get broadcast address. |
| `IPAddress` | [`GetNetwork`](#getnetwork-12)(`...`)<br>Get network address. |
| `BigInteger` | [`ToNumber`](#tonumber)(`IPAddress` ipAddress)<br>Convert IP address to number. |

## Details
### Summary
IPAddress extensions.

### Methods
#### GetNetwork [1/2]
```csharp
public static IPAddress GetNetwork(IPAddress address, IPAddress subnetMask)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `IPAddress` | address | IP address. |
| `IPAddress` | subnetMask | Subnet mask. |

##### Summary
Get network address.

##### Returns
Network address.

#### GetBroadcast [1/2]
```csharp
public static IPAddress GetBroadcast(IPAddress address, IPAddress subnetMask)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `IPAddress` | address | IP address. |
| `IPAddress` | subnetMask | Subnet mask. |

##### Summary
Get broadcast address.

##### Returns
Broadcast address.

#### GetNetwork [2/2]
```csharp
public static IPAddress GetNetwork(IPAddress address, int subnetMask)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `IPAddress` | address | IP address. |
| `int` | subnetMask | Subnet mask. |

##### Summary
Get network address.

##### Returns
Network address.

##### Exceptions
| Name | Description |
| --- | --- |
| ArgumentOutOfRangeException | Thrown when subnet mask is invalid. |

#### GetBroadcast [2/2]
```csharp
public static IPAddress GetBroadcast(IPAddress address, int subnetMask)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `IPAddress` | address | IP address. |
| `int` | subnetMask | Subnet mask. |

##### Summary
Get broadcast address.

##### Returns
Broadcast address.

##### Exceptions
| Name | Description |
| --- | --- |
| ArgumentOutOfRangeException | Thrown when subnet mask is invalid. |

#### ToNumber
```csharp
public static BigInteger ToNumber(IPAddress ipAddress)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `IPAddress` | ipAddress | IP address. |

##### Summary
Convert IP address to number.

##### Returns
IP address as number.

##### Exceptions
| Name | Description |
| --- | --- |
| ArgumentException | Invalid IP address family. |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
