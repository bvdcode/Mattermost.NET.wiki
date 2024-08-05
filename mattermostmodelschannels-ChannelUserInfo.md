# ChannelUserInfo `Public class`

## Description
Channel user information.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph Mattermost.Models.Channels
  Mattermost.Models.Channels.ChannelUserInfo[[ChannelUserInfo]]
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `string` | [`ChannelId`](#channelid)<br>Channel identifier. | `get, set` |
| `int` | [`LastViewedAt`](#lastviewedat)<br>The time in milliseconds the channel was last viewed by the user. | `get, set` |
| `int` | [`MentionCount`](#mentioncount)<br>Mentions count in channel by user. | `get, set` |
| `int` | [`MessageCount`](#messagecount)<br>How many messages are posted in the channel by user. | `get, set` |
| [`NotifyProps`](./mattermostmodels-NotifyProps) | [`NotifyProps`](#notifyprops)<br>Notify props for user in channel. | `get, set` |
| `string` | [`Roles`](#roles)<br>User roles in channel. | `get, set` |
| `long` | [`UpdatedAt`](#updatedat)<br>Last update time in milliseconds. | `get, set` |
| `string` | [`UserId`](#userid)<br>User identifier. | `get, set` |

## Details
### Summary
Channel user information.

### Constructors
#### ChannelUserInfo
```csharp
public ChannelUserInfo()
```

### Properties
#### ChannelId
```csharp
public string ChannelId { get; set; }
```
##### Summary
Channel identifier.

#### UserId
```csharp
public string UserId { get; set; }
```
##### Summary
User identifier.

#### Roles
```csharp
public string Roles { get; set; }
```
##### Summary
User roles in channel.

#### LastViewedAt
```csharp
public int LastViewedAt { get; set; }
```
##### Summary
The time in milliseconds the channel was last viewed by the user.

#### MessageCount
```csharp
public int MessageCount { get; set; }
```
##### Summary
How many messages are posted in the channel by user.

#### MentionCount
```csharp
public int MentionCount { get; set; }
```
##### Summary
Mentions count in channel by user.

#### NotifyProps
```csharp
public NotifyProps NotifyProps { get; set; }
```
##### Summary
Notify props for user in channel.

#### UpdatedAt
```csharp
public long UpdatedAt { get; set; }
```
##### Summary
Last update time in milliseconds.

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
