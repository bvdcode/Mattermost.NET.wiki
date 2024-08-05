# Team `Internal class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph Mattermost.Models.Teams
  Mattermost.Models.Teams.Team[[Team]]
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `bool` | [`AllowOpenInvite`](#allowopeninvite) | `get, set` |
| `string` | [`AllowedDomains`](#alloweddomains) | `get, set` |
| `long` | [`CreatedAt`](#createdat) | `get, set` |
| `long` | [`DeletedAt`](#deletedat) | `get, set` |
| `string` | [`Description`](#description) | `get, set` |
| `string` | [`DisplayName`](#displayname) | `get, set` |
| `string` | [`Email`](#email) | `get, set` |
| `string` | [`Id`](#id) | `get, set` |
| `string` | [`InviteId`](#inviteid) | `get, set` |
| `string` | [`Name`](#name) | `get, set` |
| `string` | [`PolicyId`](#policyid) | `get, set` |
| `string` | [`Type`](#type) | `get, set` |
| `long` | [`UpdatedAt`](#updatedat) | `get, set` |

## Details
### Constructors
#### Team
```csharp
public Team()
```

### Properties
#### Id
```csharp
public string Id { get; set; }
```

#### CreatedAt
```csharp
public long CreatedAt { get; set; }
```

#### UpdatedAt
```csharp
public long UpdatedAt { get; set; }
```

#### DeletedAt
```csharp
public long DeletedAt { get; set; }
```

#### DisplayName
```csharp
public string DisplayName { get; set; }
```

#### Name
```csharp
public string Name { get; set; }
```

#### Description
```csharp
public string Description { get; set; }
```

#### Email
```csharp
public string Email { get; set; }
```

#### Type
```csharp
public string Type { get; set; }
```

#### AllowedDomains
```csharp
public string AllowedDomains { get; set; }
```

#### InviteId
```csharp
public string InviteId { get; set; }
```

#### AllowOpenInvite
```csharp
public bool AllowOpenInvite { get; set; }
```

#### PolicyId
```csharp
public string PolicyId { get; set; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
