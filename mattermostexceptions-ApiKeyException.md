# ApiKeyException `Internal class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph Mattermost.Exceptions
  Mattermost.Exceptions.ApiKeyException[[ApiKeyException]]
  end
  subgraph System
System.Exception[[Exception]]
  end
System.Exception --> Mattermost.Exceptions.ApiKeyException
```

## Details
### Inheritance
 - `Exception`

### Constructors
#### ApiKeyException [1/4]
```csharp
public ApiKeyException()
```

#### ApiKeyException [2/4]
```csharp
public ApiKeyException(string message)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | message |   |

#### ApiKeyException [3/4]
```csharp
public ApiKeyException(string message, Exception innerException)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | message |   |
| `Exception` | innerException |   |

#### ApiKeyException [4/4]
```csharp
protected ApiKeyException(SerializationInfo info, StreamingContext context)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `SerializationInfo` | info |   |
| `StreamingContext` | context |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
