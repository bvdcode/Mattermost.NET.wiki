# PostInfo `Public class`

## Description
Base post information class.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph Mattermost.Models.Responses.Websocket
  Mattermost.Models.Responses.Websocket.PostInfo[[PostInfo]]
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `string` | [`ChannelDisplayName`](#channeldisplayname)<br>Channel display name. | `get, set` |
| `string` | [`ChannelName`](#channelname)<br>Channel name. | `get, set` |
| `string` | [`ChannelType`](#channeltype)<br>Channel type: O (open) or P (private). | `get, set` |
| `string` | [`Mentions`](#mentions)<br>Post mentions. | `get, set` |
| `string` | [`Post`](#post)<br>Post raw JSON data. | `get, set` |
| `string` | [`SenderName`](#sendername)<br>Post sender name. | `get, set` |
| `bool` | [`SetOnline`](#setonline)<br>Set online when post created. | `get, set` |
| `string` | [`TeamId`](#teamid)<br>Team identifier of channel. | `get, set` |

### Methods
#### Internal  methods
| Returns | Name |
| --- | --- |
| [`PostUpdateInfo`](./mattermostmodelsresponseswebsocket-PostUpdateInfo) | [`ToPostUpdateInfo`](#topostupdateinfo)() |

## Details
### Summary
Base post information class.

### Constructors
#### PostInfo
```csharp
public PostInfo()
```

### Methods
#### ToPostUpdateInfo
```csharp
internal PostUpdateInfo ToPostUpdateInfo()
```

### Properties
#### ChannelDisplayName
```csharp
public string ChannelDisplayName { get; set; }
```
##### Summary
Channel display name.

#### ChannelName
```csharp
public string ChannelName { get; set; }
```
##### Summary
Channel name.

#### ChannelType
```csharp
public string ChannelType { get; set; }
```
##### Summary
Channel type: O (open) or P (private).

#### Mentions
```csharp
public string Mentions { get; set; }
```
##### Summary
Post mentions.

#### Post
```csharp
public string Post { get; set; }
```
##### Summary
Post raw JSON data.

#### SenderName
```csharp
public string SenderName { get; set; }
```
##### Summary
Post sender name.

#### TeamId
```csharp
public string TeamId { get; set; }
```
##### Summary
Team identifier of channel.

#### SetOnline
```csharp
public bool SetOnline { get; set; }
```
##### Summary
Set online when post created.

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
