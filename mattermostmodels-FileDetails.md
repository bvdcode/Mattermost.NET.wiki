# FileDetails `Public class`

## Description
Remote file details.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph Mattermost.Models
  Mattermost.Models.FileDetails[[FileDetails]]
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `bool` | [`Archived`](#archived)<br>Is file archived? (Removed) | `get, set` |
| `string` | [`ChannelId`](#channelid)<br>If this file is attached to a post, the ID of that post. | `get, set` |
| `long` | [`CreateAt`](#createat)<br>The time in milliseconds a file was created. | `get, set` |
| `long` | [`DeleteAt`](#deleteat)<br>The time in milliseconds a file was deleted. | `get, set` |
| `string` | [`Extension`](#extension)<br>The extension at the end of the file name. | `get, set` |
| `bool` | [`HasPreviewImage`](#haspreviewimage)<br>If this file is an image, whether or not it has a preview-sized version. | `get, set` |
| `int` | [`Height`](#height)<br>If this file is an image, the height of the file. | `get, set` |
| `string` | [`Id`](#id)<br>The unique identifier for this file. | `get, set` |
| `string` | [`MimeType`](#mimetype)<br>The MIME type of the file. | `get, set` |
| `string` | [`MiniPreview`](#minipreview)<br>Base64 image if file has a preview. | `get, set` |
| `string` | [`Name`](#name)<br>The name of the file. | `get, set` |
| `int` | [`Size`](#size)<br>The size of the file in bytes. | `get, set` |
| `long` | [`UpdateAt`](#updateat)<br>The time in milliseconds a file was last updated. | `get, set` |
| `string` | [`UserId`](#userid)<br>The ID of the user that uploaded this file. | `get, set` |
| `int` | [`Width`](#width)<br>If this file is an image, the width of the file. | `get, set` |

## Details
### Summary
Remote file details.

### Constructors
#### FileDetails
```csharp
public FileDetails()
```

### Properties
#### Id
```csharp
public string Id { get; set; }
```
##### Summary
The unique identifier for this file.

#### UserId
```csharp
public string UserId { get; set; }
```
##### Summary
The ID of the user that uploaded this file.

#### ChannelId
```csharp
public string ChannelId { get; set; }
```
##### Summary
If this file is attached to a post, the ID of that post.

#### CreateAt
```csharp
public long CreateAt { get; set; }
```
##### Summary
The time in milliseconds a file was created.

#### UpdateAt
```csharp
public long UpdateAt { get; set; }
```
##### Summary
The time in milliseconds a file was last updated.

#### DeleteAt
```csharp
public long DeleteAt { get; set; }
```
##### Summary
The time in milliseconds a file was deleted.

#### Name
```csharp
public string Name { get; set; }
```
##### Summary
The name of the file.

#### Extension
```csharp
public string Extension { get; set; }
```
##### Summary
The extension at the end of the file name.

#### Size
```csharp
public int Size { get; set; }
```
##### Summary
The size of the file in bytes.

#### MimeType
```csharp
public string MimeType { get; set; }
```
##### Summary
The MIME type of the file.

#### Width
```csharp
public int Width { get; set; }
```
##### Summary
If this file is an image, the width of the file.

#### Height
```csharp
public int Height { get; set; }
```
##### Summary
If this file is an image, the height of the file.

#### HasPreviewImage
```csharp
public bool HasPreviewImage { get; set; }
```
##### Summary
If this file is an image, whether or not it has a preview-sized version.

#### MiniPreview
```csharp
public string MiniPreview { get; set; }
```
##### Summary
Base64 image if file has a preview.

#### Archived
```csharp
public bool Archived { get; set; }
```
##### Summary
Is file archived? (Removed)

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
