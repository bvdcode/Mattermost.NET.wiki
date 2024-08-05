# ClientWebSocketExtensions `Internal class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph Mattermost.Extensions
  Mattermost.Extensions.ClientWebSocketExtensions[[ClientWebSocketExtensions]]
  end
```

## Members
### Methods
#### Internal Static methods
| Returns | Name |
| --- | --- |
| `Task`&lt;[`WebsocketMessage`](./mattermostmodelsresponses-WebsocketMessage)&gt; | [`ReceiveAsync`](#receiveasync)(`ClientWebSocket` webSocket, `CancellationToken` cancellationToken) |
| `Task`&lt;[`WebsocketMessage`](./mattermostmodelsresponses-WebsocketMessage)&gt; | [`RequestAsync`](#requestasync)(`ClientWebSocket` webSocket, `string` action, `object` data) |
| `Task` | [`SendAsync`](#sendasync)(`ClientWebSocket` webSocket, `TObj` obj) |

## Details
### Methods
#### SendAsync
```csharp
internal static Task SendAsync<TObj>(ClientWebSocket webSocket, TObj obj)
where TObj : 
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `ClientWebSocket` | webSocket |   |
| `TObj` | obj |   |

#### ReceiveAsync
```csharp
internal static async Task<WebsocketMessage> ReceiveAsync(ClientWebSocket webSocket, CancellationToken cancellationToken)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `ClientWebSocket` | webSocket |   |
| `CancellationToken` | cancellationToken |   |

#### RequestAsync
```csharp
internal static async Task<WebsocketMessage> RequestAsync(ClientWebSocket webSocket, string action, object data)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `ClientWebSocket` | webSocket |   |
| `string` | action |   |
| `object` | data |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
