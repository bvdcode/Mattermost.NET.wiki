# LogEventArgs `Public class`

## Description
Log text message.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph Mattermost.Events
  Mattermost.Events.LogEventArgs[[LogEventArgs]]
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `string` | [`Message`](#message)<br>Text message. | `get, set` |

## Details
### Summary
Log text message.

### Constructors
#### LogEventArgs
```csharp
public LogEventArgs(string message)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | message | Text message. |

##### Summary
Create event args with specified message.

### Properties
#### Message
```csharp
public string Message { get; set; }
```
##### Summary
Text message.

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
