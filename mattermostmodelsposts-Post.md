# Post `Public class`

## Description
Post information.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph Mattermost.Models.Posts
  Mattermost.Models.Posts.Post[[Post]]
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `string` | [`ChannelId`](#channelid)<br>Channel identidier where post was created. | `get, set` |
| `long` | [`CreatedAt`](#createdat)<br>The time in milliseconds a post was created. | `get, set` |
| `long` | [`DeletedAt`](#deletedat)<br>The time in milliseconds a post was deleted. | `get, set` |
| `long` | [`EditedAt`](#editedat)<br>The time in milliseconds a post was edited. | `get, set` |
| `IEnumerable`&lt;`string`&gt; | [`FileIdentifiers`](#fileidentifiers)<br>Files attached to the post. | `get, set` |
| `string` | [`Hashtags`](#hashtags)<br>Post hashtags. | `get, set` |
| `string` | [`Id`](#id)<br>Post identifier. | `get, set` |
| `bool` | [`IsPinned`](#ispinned)<br>True if post is pinned, otherwise false. | `get, set` |
| `int` | [`LastReplyAt`](#lastreplyat)<br>The time in milliseconds when post was replied. | `get, set` |
| `string` | [`OriginalId`](#originalid) | `get, set` |
| `string` | [`PendingPostId`](#pendingpostid) | `get, set` |
| `Dictionary`&lt;`string`, `object`&gt; | [`Props`](#props)<br>Post metadata. | `get, set` |
| `int` | [`ReplyCount`](#replycount)<br>Reply post count (thread messages count). | `get, set` |
| `string` | [`RootId`](#rootid)<br>Root post identidier if the post is child of thread. | `get, set` |
| `string` | [`Text`](#text)<br>Post text message. | `get, set` |
| `string` | [`Type`](#type) | `get, set` |
| `long` | [`UpdatedAt`](#updatedat)<br>The time in milliseconds a post was last updated. | `get, set` |
| `string` | [`UserId`](#userid)<br>User who created the post. | `get, set` |

## Details
### Summary
Post information.

### Constructors
#### Post
```csharp
public Post()
```

### Properties
#### Id
```csharp
public string Id { get; set; }
```
##### Summary
Post identifier.

#### CreatedAt
```csharp
public long CreatedAt { get; set; }
```
##### Summary
The time in milliseconds a post was created.

#### UpdatedAt
```csharp
public long UpdatedAt { get; set; }
```
##### Summary
The time in milliseconds a post was last updated.

#### EditedAt
```csharp
public long EditedAt { get; set; }
```
##### Summary
The time in milliseconds a post was edited.

#### DeletedAt
```csharp
public long DeletedAt { get; set; }
```
##### Summary
The time in milliseconds a post was deleted.

#### IsPinned
```csharp
public bool IsPinned { get; set; }
```
##### Summary
True if post is pinned, otherwise false.

#### UserId
```csharp
public string UserId { get; set; }
```
##### Summary
User who created the post.

#### ChannelId
```csharp
public string ChannelId { get; set; }
```
##### Summary
Channel identidier where post was created.

#### RootId
```csharp
public string RootId { get; set; }
```
##### Summary
Root post identidier if the post is child of thread.

#### OriginalId
```csharp
public string OriginalId { get; set; }
```
##### Summary


#### Text
```csharp
public string Text { get; set; }
```
##### Summary
Post text message.

#### Type
```csharp
public string Type { get; set; }
```
##### Summary


#### Hashtags
```csharp
public string Hashtags { get; set; }
```
##### Summary
Post hashtags.

#### PendingPostId
```csharp
public string PendingPostId { get; set; }
```
##### Summary


#### ReplyCount
```csharp
public int ReplyCount { get; set; }
```
##### Summary
Reply post count (thread messages count).

#### LastReplyAt
```csharp
public int LastReplyAt { get; set; }
```
##### Summary
The time in milliseconds when post was replied.

#### FileIdentifiers
```csharp
public IEnumerable<string> FileIdentifiers { get; set; }
```
##### Summary
Files attached to the post.

#### Props
```csharp
public Dictionary<string, object> Props { get; set; }
```
##### Summary
Post metadata.

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
