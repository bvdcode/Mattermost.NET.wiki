# MessageEventArgs `Public class`

## Description
Update event message data.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph Mattermost.Events
  Mattermost.Events.MessageEventArgs[[MessageEventArgs]]
  end
  subgraph System
System.EventArgs[[EventArgs]]
  end
System.EventArgs --> Mattermost.Events.MessageEventArgs
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `CancellationToken` | [`CancellationToken`](#cancellationtoken)<br>Cancellation token from [IMattermostClient](./mattermost-IMattermostClient).StartReceivingAsync(System.Threading.CancellationToken) | `get` |
| [`IMattermostClient`](./mattermost-IMattermostClient) | [`Client`](#client)<br>Mattermost client instance. | `get, set` |
| [`PostUpdateInfo`](./mattermostmodelsresponseswebsocket-PostUpdateInfo) | [`Message`](#message)<br>Received message. | `get` |

## Details
### Summary
Update event message data.

### Inheritance
 - `EventArgs`

### Constructors
#### MessageEventArgs
```csharp
internal MessageEventArgs(IMattermostClient mattermostBot, WebsocketMessage response, CancellationToken cancellationToken)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`IMattermostClient`](./mattermost-IMattermostClient) | mattermostBot |   |
| [`WebsocketMessage`](./mattermostmodelsresponses-WebsocketMessage) | response |   |
| `CancellationToken` | cancellationToken |   |

### Properties
#### Client
```csharp
public IMattermostClient Client { get; set; }
```
##### Summary
Mattermost client instance.

#### CancellationToken
```csharp
public CancellationToken CancellationToken { get; }
```
##### Summary
Cancellation token from [IMattermostClient](./mattermost-IMattermostClient).StartReceivingAsync(System.Threading.CancellationToken)

#### Message
```csharp
public PostUpdateInfo Message { get; }
```
##### Summary
Received message.

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
