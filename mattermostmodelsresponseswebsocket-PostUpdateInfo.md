# PostUpdateInfo `Public class`

## Description
Post update information.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph Mattermost.Models.Responses.Websocket
  Mattermost.Models.Responses.Websocket.PostUpdateInfo[[PostUpdateInfo]]
  Mattermost.Models.Responses.Websocket.PostInfo[[PostInfo]]
  end
Mattermost.Models.Responses.Websocket.PostInfo --> Mattermost.Models.Responses.Websocket.PostUpdateInfo
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| [`Post`](./mattermostmodelsposts-Post) | [`Post`](#post)<br>Post information. | `get, set` |

## Details
### Summary
Post update information.

### Inheritance
 - [
`PostInfo`
](./mattermostmodelsresponseswebsocket-PostInfo)

### Constructors
#### PostUpdateInfo
```csharp
public PostUpdateInfo()
```

### Properties
#### Post
```csharp
public Post Post { get; set; }
```
##### Summary
Post information.

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
