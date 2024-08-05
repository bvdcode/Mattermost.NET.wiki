# ActionRequest `Internal class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph Mattermost.Models.Requests.Websocket
  Mattermost.Models.Requests.Websocket.ActionRequest[[ActionRequest]]
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `string` | [`Action`](#action) | `get, set` |
| `object` | [`Data`](#data) | `get, set` |
| `int` | [`Seq`](#seq) | `get, set` |

## Details
### Constructors
#### ActionRequest
```csharp
public ActionRequest()
```

### Properties
#### Seq
```csharp
public int Seq { get; set; }
```

#### Action
```csharp
public string Action { get; set; }
```

#### Data
```csharp
public object Data { get; set; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
