# MattermostClient `Public class`

## Description
.NET API client for Mattermost servers with websocket polling.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph Mattermost
  Mattermost.MattermostClient[[MattermostClient]]
  Mattermost.IMattermostClient[[IMattermostClient]]
  class Mattermost.IMattermostClient interfaceStyle;
  end
Mattermost.IMattermostClient --> Mattermost.MattermostClient
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| [`User`](./mattermostmodelsusers-User) | [`CurrentUserInfo`](#currentuserinfo)<br>Bot user information. | `get` |
| `Uri` | [`ServerAddress`](#serveraddress)<br>Base server address. | `get` |

### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `Task`&lt;[`ChannelUserInfo`](./mattermostmodelschannels-ChannelUserInfo)&gt; | [`AddUserToChannelAsync`](#addusertochannelasync)(`string` channelId, `string` userId)<br>Add user to channel. |
| `Task`&lt;`bool`&gt; | [`ArchiveChannelAsync`](#archivechannelasync)(`string` channelId)<br>Archive channel by specified channel identifier. |
| `Task`&lt;[`Channel`](./mattermostmodelschannels-Channel)&gt; | [`CreateChannelAsync`](#createchannelasync)(`string` teamId, `string` name, `string` displayName, [`ChannelType`](./mattermostenums-ChannelType) channelType, `string` purpose, `string` header)<br>Create simple channel with specified users. |
| `Task`&lt;[`Channel`](./mattermostmodelschannels-Channel)&gt; | [`CreateGroupChannelAsync`](#creategroupchannelasync)(`string``[]` userIds)<br>Create group channel with specified users. |
| `Task`&lt;`bool`&gt; | [`DeletePostAsync`](#deletepostasync)(`string` postId)<br>Delete post with specified post identifier. |
| `Task`&lt;`bool`&gt; | [`DeleteUserFromChannelAsync`](#deleteuserfromchannelasync)(`string` channelId, `string` userId)<br>Delete user from channel. |
| `Task`&lt;[`Channel`](./mattermostmodelschannels-Channel)&gt; | [`FindChannelByName`](#findchannelbyname)(`string` teamId, `string` channelName)<br>Find channel by channel name and team identifier. |
| `Task`&lt;`byte``[]`&gt; | [`GetFileAsync`](#getfileasync)(`string` fileId)<br>Get file by identifier. |
| `Task`&lt;[`FileDetails`](./mattermostmodels-FileDetails)&gt; | [`GetFileDetailsAsync`](#getfiledetailsasync)(`string` fileId)<br>Get file details by specified identifier. |
| `Task`&lt;[`Post`](./mattermostmodelsposts-Post)&gt; | [`GetPostAsync`](#getpostasync)(`string` postId)<br>Get post by identifier. |
| `Task`&lt;[`User`](./mattermostmodelsusers-User)&gt; | [`GetUserAsync`](#getuserasync)(`string` userId)<br>Get user by identifier. |
| `Task`&lt;[`User`](./mattermostmodelsusers-User)&gt; | [`GetUserByUsernameAsync`](#getuserbyusernameasync)(`string` username)<br>Get user by username. |
| `Task`&lt;[`Post`](./mattermostmodelsposts-Post)&gt; | [`SendMessageAsync`](#sendmessageasync)(`string` channelId, `string` message, `string` replyToPostId, [`MessagePriority`](./mattermostenums-MessagePriority) priority, `IEnumerable`&lt;`string`&gt; files) |
| `Task`&lt;`bool`&gt; | [`SetChannelCallStateAsync`](#setchannelcallstateasync)(`string` channelId, `bool` isCallsEnabled)<br>Set call state for channel identifier. |
| `Task` | [`StartReceivingAsync`](#startreceivingasync-12)(`...`)<br>Create receiver Task with websocket polling. |
| `Task`&lt;[`Post`](./mattermostmodelsposts-Post)&gt; | [`UpdatePostAsync`](#updatepostasync)(`string` postId, `string` newText)<br>Update message text for specified post identifier. |
| `Task`&lt;[`FileDetails`](./mattermostmodels-FileDetails)&gt; | [`UploadFileAsync`](#uploadfileasync)(`string` channelId, `string` filePath, `Action`&lt;`int`&gt; progressChanged) |

## Details
### Summary
.NET API client for Mattermost servers with websocket polling.

### Inheritance
 - [
`IMattermostClient`
](./mattermost-IMattermostClient)

### Constructors
#### MattermostClient [1/3]
```csharp
public MattermostClient(string apiToken)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | apiToken | JWT API token. |

##### Summary
Create [MattermostClient](mattermost-MattermostClient) with specified JWT access token.

##### Exceptions
| Name | Description |
| --- | --- |
| ArgumentException |  |

#### MattermostClient [2/3]
```csharp
public MattermostClient(string serverUrl, string apiToken)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | serverUrl | Server URL with HTTP(S) scheme. |
| `string` | apiToken | JWT API token. |

##### Summary
Create [MattermostClient](mattermost-MattermostClient) with specified server address JWT access token.

##### Exceptions
| Name | Description |
| --- | --- |
| ArgumentException |  |

#### MattermostClient [3/3]
```csharp
public MattermostClient(Uri serverUri, string apiToken)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Uri` | serverUri | Server URI with HTTP(S) scheme. |
| `string` | apiToken | JWT API token. |

##### Summary
Create [MattermostClient](mattermost-MattermostClient) with specified server address JWT access token.

##### Exceptions
| Name | Description |
| --- | --- |
| ArgumentException |  |

### Methods
#### StartReceivingAsync [1/2]
```csharp
public virtual Task StartReceivingAsync()
```
##### Summary
Create receiver Task with websocket polling.

##### Returns
Receiver task.

##### Exceptions
| Name | Description |
| --- | --- |
| [ApiKeyException](./mattermostexceptions-ApiKeyException) |  |

#### StartReceivingAsync [2/2]
```csharp
public virtual async Task StartReceivingAsync(CancellationToken cancellationToken)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `CancellationToken` | cancellationToken |   |

##### Summary
Create receiver Task with websocket polling.

##### Returns
Receiver task.

##### Exceptions
| Name | Description |
| --- | --- |
| [ApiKeyException](./mattermostexceptions-ApiKeyException) |  |

#### SendMessageAsync
```csharp
public virtual async Task<Post> SendMessageAsync(string channelId, string message, string replyToPostId, MessagePriority priority, IEnumerable<string> files)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | channelId |   |
| `string` | message |   |
| `string` | replyToPostId |   |
| [`MessagePriority`](./mattermostenums-MessagePriority) | priority |   |
| `IEnumerable`&lt;`string`&gt; | files |   |

#### UpdatePostAsync
```csharp
public virtual async Task<Post> UpdatePostAsync(string postId, string newText)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | postId | Post identifier. |
| `string` | newText | New message text (Markdown supported). |

##### Summary
Update message text for specified post identifier.

##### Returns
Updated post.

#### DeletePostAsync
```csharp
public virtual async Task<bool> DeletePostAsync(string postId)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | postId | Post identifier. |

##### Summary
Delete post with specified post identifier.

##### Returns
True if deleted, otherwise false.

#### CreateGroupChannelAsync
```csharp
public virtual async Task<Channel> CreateGroupChannelAsync(string[] userIds)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string``[]` | userIds | Participant users. |

##### Summary
Create group channel with specified users.

##### Returns
Created channel info.

#### CreateChannelAsync
```csharp
public virtual async Task<Channel> CreateChannelAsync(string teamId, string name, string displayName, ChannelType channelType, string purpose, string header)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | teamId | Team identifier. |
| `string` | name | Channel name. |
| `string` | displayName | Channel display name. |
| [`ChannelType`](./mattermostenums-ChannelType) | channelType | Channel type: open or private. |
| `string` | purpose | Channel purpose (optional). |
| `string` | header | Channel header (optional). |

##### Summary
Create simple channel with specified users.

##### Returns
Created channel info.

#### GetUserAsync
```csharp
public virtual async Task<User> GetUserAsync(string userId)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | userId | User identifier. |

##### Summary
Get user by identifier.

##### Returns
User information.

#### GetUserByUsernameAsync
```csharp
public virtual async Task<User> GetUserByUsernameAsync(string username)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | username | Username. |

##### Summary
Get user by username.

##### Returns
User information.

#### AddUserToChannelAsync
```csharp
public virtual async Task<ChannelUserInfo> AddUserToChannelAsync(string channelId, string userId)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | channelId | Channel identifier. |
| `string` | userId | User identifier. |

##### Summary
Add user to channel.

##### Returns
Channel user information.

#### DeleteUserFromChannelAsync
```csharp
public virtual async Task<bool> DeleteUserFromChannelAsync(string channelId, string userId)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | channelId | Channel identifier. |
| `string` | userId | User identifier. |

##### Summary
Delete user from channel.

##### Returns
True if deleted, otherwise false.

#### UploadFileAsync
```csharp
public virtual async Task<FileDetails> UploadFileAsync(string channelId, string filePath, Action<int> progressChanged)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | channelId |   |
| `string` | filePath |   |
| `Action`&lt;`int`&gt; | progressChanged |   |

#### GetFileDetailsAsync
```csharp
public virtual async Task<FileDetails> GetFileDetailsAsync(string fileId)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | fileId | File identifier. |

##### Summary
Get file details by specified identifier.

##### Returns
File details.

#### FindChannelByName
```csharp
public virtual async Task<Channel> FindChannelByName(string teamId, string channelName)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | teamId | Team identifier where channel is exists. |
| `string` | channelName | Channel name. |

##### Summary
Find channel by channel name and team identifier.

##### Returns
Channel info.

#### SetChannelCallStateAsync
```csharp
public virtual async Task<bool> SetChannelCallStateAsync(string channelId, bool isCallsEnabled)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | channelId | Channel identifier where calls must be in specified state. |
| `bool` | isCallsEnabled | New state. |

##### Summary
Set call state for channel identifier.

#### ArchiveChannelAsync
```csharp
public virtual async Task<bool> ArchiveChannelAsync(string channelId)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | channelId | Channel identifier. |

##### Summary
Archive channel by specified channel identifier.

#### GetPostAsync
```csharp
public virtual async Task<Post> GetPostAsync(string postId)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | postId | Post identifier. |

##### Summary
Get post by identifier.

##### Returns
Post information.

#### GetFileAsync
```csharp
public virtual async Task<byte> GetFileAsync(string fileId)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | fileId | File identifier. |

##### Summary
Get file by identifier.

##### Returns
File bytes.

### Properties
#### CurrentUserInfo
```csharp
public virtual User CurrentUserInfo { get; }
```
##### Summary
Bot user information.

#### ServerAddress
```csharp
public virtual Uri ServerAddress { get; }
```
##### Summary
Base server address.

### Events
#### OnMessageReceived
```csharp
public event EventHandler<MessageEventArgs> OnMessageReceived
```
##### Summary
Event called when new message received.

#### OnLogMessage
```csharp
public event EventHandler<LogEventArgs> OnLogMessage
```
##### Summary
Event callen when log message created.

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
