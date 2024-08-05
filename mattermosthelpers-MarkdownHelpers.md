# MarkdownHelpers `Internal class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph Mattermost.Helpers
  Mattermost.Helpers.MarkdownHelpers[[MarkdownHelpers]]
  end
```

## Members
### Methods
#### Internal Static methods
| Returns | Name |
| --- | --- |
| `string` | [`Bold`](#bold)(`string` text) |
| `string` | [`BoldItalic`](#bolditalic)(`string` text) |
| `string` | [`ChannelMention`](#channelmention)(`string` channelName) |
| `string` | [`CodeBlock`](#codeblock)(`string` text, [`CodeLanguage`](./mattermostmodelsenums-CodeLanguage) language) |
| `string` | [`Escape`](#escape)(`string` text) |
| `string` | [`Header`](#header)(`string` text, `int` level) |
| `string` | [`Image`](#image)(`string` altText, `string` url) |
| `string` | [`InlineCode`](#inlinecode)(`string` text) |
| `string` | [`Italic`](#italic)(`string` text) |
| `string` | [`Link`](#link)(`string` text, `string` url) |
| `string` | [`Mention`](#mention)(`string` username) |
| `string` | [`OrderedList`](#orderedlist)(`string``[]` items) |
| `string` | [`Quote`](#quote)(`string` text) |
| `string` | [`StrikeThrough`](#strikethrough)(`string` text) |
| `string` | [`TaskList`](#tasklist-12)(`...`) |
| `string` | [`UnorderedList`](#unorderedlist-12)(`...`) |

## Details
### Constructors
#### MarkdownHelpers
```csharp
public MarkdownHelpers()
```

### Methods
#### Bold
```csharp
internal static string Bold(string text)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | text |   |

#### Italic
```csharp
internal static string Italic(string text)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | text |   |

#### BoldItalic
```csharp
internal static string BoldItalic(string text)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | text |   |

#### StrikeThrough
```csharp
internal static string StrikeThrough(string text)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | text |   |

#### InlineCode
```csharp
internal static string InlineCode(string text)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | text |   |

#### CodeBlock
```csharp
internal static string CodeBlock(string text, CodeLanguage language)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | text |   |
| [`CodeLanguage`](./mattermostmodelsenums-CodeLanguage) | language |   |

#### Quote
```csharp
internal static string Quote(string text)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | text |   |

#### Link
```csharp
internal static string Link(string text, string url)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | text |   |
| `string` | url |   |

#### Image
```csharp
internal static string Image(string altText, string url)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | altText |   |
| `string` | url |   |

#### Mention
```csharp
internal static string Mention(string username)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | username |   |

#### ChannelMention
```csharp
internal static string ChannelMention(string channelName)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | channelName |   |

#### Header
```csharp
internal static string Header(string text, int level)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | text |   |
| `int` | level |   |

#### OrderedList
```csharp
internal static string OrderedList(string[] items)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string``[]` | items |   |

#### UnorderedList [1/2]
```csharp
internal static string UnorderedList(string[] items)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string``[]` | items |   |

#### UnorderedList [2/2]
```csharp
internal static string UnorderedList((string Item1, int Item2)[] values)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| (`string` Item1, `int` Item2)`[]` | values |   |

#### TaskList [1/2]
```csharp
internal static string TaskList(string[] items)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string``[]` | items |   |

#### TaskList [2/2]
```csharp
internal static string TaskList((string Item1, bool Item2)[] items)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| (`string` Item1, `bool` Item2)`[]` | items |   |

#### Escape
```csharp
internal static string Escape(string text)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | text |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
