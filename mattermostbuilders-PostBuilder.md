# PostBuilder `Public class`

## Description
Mattermost post builder.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph Mattermost.Builders
  Mattermost.Builders.PostBuilder[[PostBuilder]]
  end
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| [`PostBuilder`](mattermostbuilders-PostBuilder) | [`AddFile`](#addfile)(`string` fileId)<br>Attach file to post by file identifier. |
| [`PostBuilder`](mattermostbuilders-PostBuilder) | [`AddText`](#addtext)(`string` text)<br>Set post text message. |
| [`PostBuilder`](mattermostbuilders-PostBuilder) | [`ReplyToPostId`](#replytopostid)(`string` rootPostId)<br>Reply to specified root post identifier. |
| `Task`&lt;[`Post`](./mattermostmodelsposts-Post)&gt; | [`SendMessageAsync`](#sendmessageasync)()<br>Sent completed post to specified channel. |
| [`PostBuilder`](mattermostbuilders-PostBuilder) | [`SetPriority`](#setpriority)([`MessagePriority`](./mattermostenums-MessagePriority) messagePriority)<br>Set post priority. |
| [`PostBuilder`](mattermostbuilders-PostBuilder) | [`ToChannel`](#tochannel)(`string` channelId)<br>Send post to specified channel. |

## Details
### Summary
Mattermost post builder.

### Constructors
#### PostBuilder
```csharp
internal PostBuilder(IMattermostClient client)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`IMattermostClient`](./mattermost-IMattermostClient) | client |   |

### Methods
#### ToChannel
```csharp
public PostBuilder ToChannel(string channelId)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | channelId | Channel identifier. |

##### Summary
Send post to specified channel.

##### Returns
Current builder.

##### Exceptions
| Name | Description |
| --- | --- |
| ArgumentException | If channel identifier is empty or null. |

#### AddText
```csharp
public PostBuilder AddText(string text)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | text | Text message (markdown supported). |

##### Summary
Set post text message.

##### Returns
Current builder.

#### ReplyToPostId
```csharp
public PostBuilder ReplyToPostId(string rootPostId)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | rootPostId | Post identifier. |

##### Summary
Reply to specified root post identifier.

##### Returns
Current builder.

#### SetPriority
```csharp
public PostBuilder SetPriority(MessagePriority messagePriority)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`MessagePriority`](./mattermostenums-MessagePriority) | messagePriority | Post priority. |

##### Summary
Set post priority.

##### Returns
Current buidler.

#### AddFile
```csharp
public PostBuilder AddFile(string fileId)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | fileId | File identifier. |

##### Summary
Attach file to post by file identifier.

##### Returns
Current builder.

##### Exceptions
| Name | Description |
| --- | --- |
| ArgumentNullException | If file identifier is empty. |

#### SendMessageAsync
```csharp
public Task<Post> SendMessageAsync()
```
##### Summary
Sent completed post to specified channel.

##### Returns
Created post.

##### Exceptions
| Name | Description |
| --- | --- |
| ArgumentException |  |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
