# WebsocketMessage `Internal class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph Mattermost.Models.Responses
  Mattermost.Models.Responses.WebsocketMessage[[WebsocketMessage]]
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `object` | [`Data`](#data) | `get, set` |
| [`MattermostEvent`](./mattermostenums-MattermostEvent) | [`Event`](#event) | `get` |
| `string` | [`EventText`](#eventtext) | `get, set` |
| `string` | [`Json`](#json) | `get` |
| `string` | [`Raw`](#raw) | `get, set` |
| `int` | [`Seq`](#seq) | `get, set` |
| [`MattermostStatus`](./mattermostenums-MattermostStatus) | [`Status`](#status) | `get` |
| `string` | [`StatusText`](#statustext) | `get, set` |

### Methods
#### Internal  methods
| Returns | Name |
| --- | --- |
| `TObj` | [`GetData`](#getdata)() |

## Details
### Constructors
#### WebsocketMessage
```csharp
public WebsocketMessage()
```

### Methods
#### GetData
```csharp
internal TObj GetData<TObj>()
where TObj : 
```

### Properties
#### StatusText
```csharp
public string StatusText { get; set; }
```

#### EventText
```csharp
public string EventText { get; set; }
```

#### Seq
```csharp
public int Seq { get; set; }
```

#### Data
```csharp
public object Data { get; set; }
```

#### Event
```csharp
public MattermostEvent Event { get; }
```

#### Status
```csharp
public MattermostStatus Status { get; }
```

#### Raw
```csharp
public string Raw { get; set; }
```

#### Json
```csharp
public string Json { get; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
