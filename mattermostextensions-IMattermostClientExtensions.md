# IMattermostClientExtensions `Public class`

## Description
Extensions for [IMattermostClient](./mattermost-IMattermostClient)

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph Mattermost.Extensions
  Mattermost.Extensions.IMattermostClientExtensions[[IMattermostClientExtensions]]
  end
```

## Members
### Methods
#### Public Static methods
| Returns | Name |
| --- | --- |
| [`PostBuilder`](./mattermostbuilders-PostBuilder) | [`CreatePostBuilder`](#createpostbuilder)([`IMattermostClient`](./mattermost-IMattermostClient) client)<br>Create post builder. |

## Details
### Summary
Extensions for [IMattermostClient](./mattermost-IMattermostClient)

### Methods
#### CreatePostBuilder
```csharp
public static PostBuilder CreatePostBuilder(IMattermostClient client)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`IMattermostClient`](./mattermost-IMattermostClient) | client | Mattermost client. |

##### Summary
Create post builder.

##### Returns
Created builder.

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
