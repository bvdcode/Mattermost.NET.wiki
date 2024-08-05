# NotifyProps `Public class`

## Description
User notification properties.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph Mattermost.Models
  Mattermost.Models.NotifyProps[[NotifyProps]]
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `string` | [`Channel`](#channel)<br>Set to "true" to enable channel-wide notifications (@channel, @all, etc.), "false" to disable. Defaults to "true". | `get, set` |
| `string` | [`Desktop`](#desktop)<br>Set to "all" to receive desktop notifications for all activity, "mention" for mentions and direct messages only, <br>            and "none" to disable. Defaults to "all". | `get, set` |
| `string` | [`DesktopSound`](#desktopsound)<br>Set to "true" to enable sound on desktop notifications, "false" to disable. Defaults to "true". | `get, set` |
| `string` | [`Email`](#email)<br>Set to "true" to enable email notifications, "false" to disable. Defaults to "true". | `get, set` |
| `string` | [`FirstName`](#firstname)<br>Set to "true" to enable mentions for first name. Defaults to "true" if a first name is set, "false" otherwise. | `get, set` |
| `string` | [`MentionKeys`](#mentionkeys)<br>Set to "true" to enable mentions for mention keys. Defaults to "true" if a first name is set, "false" otherwise. | `get, set` |
| `string` | [`Push`](#push)<br>Set to "all" to receive push notifications for all activity, "mention" for mentions and direct messages only, <br>            and "none" to disable. Defaults to "mention". | `get, set` |

## Details
### Summary
User notification properties.

### Constructors
#### NotifyProps
```csharp
public NotifyProps()
```

### Properties
#### Channel
```csharp
public string Channel { get; set; }
```
##### Summary
Set to "true" to enable channel-wide notifications (@channel, @all, etc.), "false" to disable. Defaults to "true".

#### Desktop
```csharp
public string Desktop { get; set; }
```
##### Summary
Set to "all" to receive desktop notifications for all activity, "mention" for mentions and direct messages only, 
            and "none" to disable. Defaults to "all".

#### DesktopSound
```csharp
public string DesktopSound { get; set; }
```
##### Summary
Set to "true" to enable sound on desktop notifications, "false" to disable. Defaults to "true".

#### Email
```csharp
public string Email { get; set; }
```
##### Summary
Set to "true" to enable email notifications, "false" to disable. Defaults to "true".

#### FirstName
```csharp
public string FirstName { get; set; }
```
##### Summary
Set to "true" to enable mentions for first name. Defaults to "true" if a first name is set, "false" otherwise.

#### MentionKeys
```csharp
public string MentionKeys { get; set; }
```
##### Summary
Set to "true" to enable mentions for mention keys. Defaults to "true" if a first name is set, "false" otherwise.

#### Push
```csharp
public string Push { get; set; }
```
##### Summary
Set to "all" to receive push notifications for all activity, "mention" for mentions and direct messages only, 
            and "none" to disable. Defaults to "mention".

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
