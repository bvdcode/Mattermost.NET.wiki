# FileResponse `Internal class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph Mattermost.Models
  Mattermost.Models.FileResponse[[FileResponse]]
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `IEnumerable`&lt;[`FileDetails`](./mattermostmodels-FileDetails)&gt; | [`Files`](#files) | `get, set` |

## Details
### Constructors
#### FileResponse
```csharp
public FileResponse()
```

### Properties
#### Files
```csharp
public IEnumerable<FileDetails> Files { get; set; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
