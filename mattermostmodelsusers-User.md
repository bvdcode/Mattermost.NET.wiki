# User `Public class`

## Description
User information.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph Mattermost.Models.Users
  Mattermost.Models.Users.User[[User]]
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `string` | [`AuthData`](#authdata)<br>User authentication data. | `get, set` |
| `string` | [`AuthService`](#authservice)<br>User authentication service (ex. Gitlab, GMail etc.) | `get, set` |
| `string` | [`BotDescription`](#botdescription)<br>If is bot, description here. | `get, set` |
| `long` | [`CreatedAt`](#createdat)<br>The time in milliseconds a user was created. | `get, set` |
| `int` | [`DeletedAt`](#deletedat)<br>The time in milliseconds a user was deleted. | `get, set` |
| `bool` | [`DisableWelcomeEmail`](#disablewelcomeemail)<br>Disable welcome email for the user. | `get, set` |
| `string` | [`Email`](#email)<br>E-Mail. | `get, set` |
| `string` | [`FirstName`](#firstname)<br>First name. | `get, set` |
| `string` | [`Id`](#id)<br>User identifier. | `get, set` |
| `bool` | [`IsBot`](#isbot)<br>Is bot? | `get, set` |
| `string` | [`LastName`](#lastname)<br>Last name. | `get, set` |
| `long` | [`LastPasswordUpdate`](#lastpasswordupdate)<br>The time in milliseconds a user password was last updated. | `get, set` |
| `long` | [`LastPictureUpdate`](#lastpictureupdate)<br>The time in milliseconds a user picture was last updated. | `get, set` |
| `string` | [`Locale`](#locale)<br>User locale (ex. en-US, ru-RU etc.) | `get, set` |
| `string` | [`Nickname`](#nickname)<br>User nickname. | `get, set` |
| [`NotifyProps`](./mattermostmodels-NotifyProps) | [`NotifyProps`](#notifyprops)<br>User notify properties. | `get, set` |
| `string` | [`Position`](#position)<br>User position. | `get, set` |
| `string` | [`Roles`](#roles)<br>User roles. | `get, set` |
| [`Timezone`](./mattermostmodelsusers-Timezone) | [`Timezone`](#timezone)<br>User timezone. | `get, set` |
| `long` | [`UpdatedAt`](#updatedat)<br>The time in milliseconds a user was last updated. | `get, set` |
| `string` | [`Username`](#username)<br>Username. | `get, set` |

## Details
### Summary
User information.

### Constructors
#### User
```csharp
public User()
```

### Properties
#### Id
```csharp
public string Id { get; set; }
```
##### Summary
User identifier.

#### CreatedAt
```csharp
public long CreatedAt { get; set; }
```
##### Summary
The time in milliseconds a user was created.

#### UpdatedAt
```csharp
public long UpdatedAt { get; set; }
```
##### Summary
The time in milliseconds a user was last updated.

#### DeletedAt
```csharp
public int DeletedAt { get; set; }
```
##### Summary
The time in milliseconds a user was deleted.

#### Username
```csharp
public string Username { get; set; }
```
##### Summary
Username.

#### AuthData
```csharp
public string AuthData { get; set; }
```
##### Summary
User authentication data.

#### AuthService
```csharp
public string AuthService { get; set; }
```
##### Summary
User authentication service (ex. Gitlab, GMail etc.)

#### Email
```csharp
public string Email { get; set; }
```
##### Summary
E-Mail.

#### Nickname
```csharp
public string Nickname { get; set; }
```
##### Summary
User nickname.

#### FirstName
```csharp
public string FirstName { get; set; }
```
##### Summary
First name.

#### LastName
```csharp
public string LastName { get; set; }
```
##### Summary
Last name.

#### Position
```csharp
public string Position { get; set; }
```
##### Summary
User position.

#### Roles
```csharp
public string Roles { get; set; }
```
##### Summary
User roles.

#### NotifyProps
```csharp
public NotifyProps NotifyProps { get; set; }
```
##### Summary
User notify properties.

#### LastPasswordUpdate
```csharp
public long LastPasswordUpdate { get; set; }
```
##### Summary
The time in milliseconds a user password was last updated.

#### LastPictureUpdate
```csharp
public long LastPictureUpdate { get; set; }
```
##### Summary
The time in milliseconds a user picture was last updated.

#### Locale
```csharp
public string Locale { get; set; }
```
##### Summary
User locale (ex. en-US, ru-RU etc.)

#### Timezone
```csharp
public Timezone Timezone { get; set; }
```
##### Summary
User timezone.

#### IsBot
```csharp
public bool IsBot { get; set; }
```
##### Summary
Is bot?

#### BotDescription
```csharp
public string BotDescription { get; set; }
```
##### Summary
If is bot, description here.

#### DisableWelcomeEmail
```csharp
public bool DisableWelcomeEmail { get; set; }
```
##### Summary
Disable welcome email for the user.

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
