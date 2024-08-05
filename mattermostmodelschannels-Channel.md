# Channel `Public class`

## Description
Channel information.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph Mattermost.Models.Channels
  Mattermost.Models.Channels.Channel[[Channel]]
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `long` | [`CreatedAt`](#createdat)<br>The time in milliseconds a channel was created. | `get, set` |
| `string` | [`CreatorUserId`](#creatoruserid)<br>User identifier who created the channel. | `get, set` |
| `long` | [`DeletedAt`](#deletedat)<br>The time in milliseconds a channel was deleted. | `get, set` |
| `string` | [`DisplayName`](#displayname)<br>Channel diplay name. | `get, set` |
| `string` | [`Header`](#header)<br>Channel header. | `get, set` |
| `string` | [`Id`](#id)<br>Channel identifier. | `get, set` |
| `long` | [`LastPostAt`](#lastpostat)<br>The time in milliseconds of the last post of a channel. | `get, set` |
| `string` | [`Link`](#link)<br>Channel link. | `get, set` |
| `string` | [`Name`](#name)<br>Channel name. | `get, set` |
| `string` | [`Purpose`](#purpose)<br>Channel purpose. | `get, set` |
| `string` | [`TeamId`](#teamid)<br>Team identifier who has the channel. | `get, set` |
| `int` | [`TotalMessageCount`](#totalmessagecount)<br>Total channel messages count. | `get, set` |
| `string` | [`Type`](#type)<br>Channel type: O (open) and P (private). | `get, set` |
| `long` | [`UpdatedAt`](#updatedat)<br>The time in milliseconds a channel was last updated. | `get, set` |

## Details
### Summary
Channel information.

### Constructors
#### Channel
```csharp
public Channel()
```

### Properties
#### Id
```csharp
public string Id { get; set; }
```
##### Summary
Channel identifier.

#### CreatedAt
```csharp
public long CreatedAt { get; set; }
```
##### Summary
The time in milliseconds a channel was created.

#### UpdatedAt
```csharp
public long UpdatedAt { get; set; }
```
##### Summary
The time in milliseconds a channel was last updated.

#### DeletedAt
```csharp
public long DeletedAt { get; set; }
```
##### Summary
The time in milliseconds a channel was deleted.

#### TeamId
```csharp
public string TeamId { get; set; }
```
##### Summary
Team identifier who has the channel.

#### Type
```csharp
public string Type { get; set; }
```
##### Summary
Channel type: O (open) and P (private).

#### DisplayName
```csharp
public string DisplayName { get; set; }
```
##### Summary
Channel diplay name.

#### Name
```csharp
public string Name { get; set; }
```
##### Summary
Channel name.

#### Header
```csharp
public string Header { get; set; }
```
##### Summary
Channel header.

#### Purpose
```csharp
public string Purpose { get; set; }
```
##### Summary
Channel purpose.

#### LastPostAt
```csharp
public long LastPostAt { get; set; }
```
##### Summary
The time in milliseconds of the last post of a channel.

#### TotalMessageCount
```csharp
public int TotalMessageCount { get; set; }
```
##### Summary
Total channel messages count.

#### CreatorUserId
```csharp
public string CreatorUserId { get; set; }
```
##### Summary
User identifier who created the channel.

#### Link
```csharp
public string Link { get; set; }
```
##### Summary
Channel link.

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
