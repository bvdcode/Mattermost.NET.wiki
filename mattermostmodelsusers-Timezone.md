# Timezone `Public class`

## Description
User timezone.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph Mattermost.Models.Users
  Mattermost.Models.Users.Timezone[[Timezone]]
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `string` | [`AutomaticTimezone`](#automatictimezone)<br>This value is set automatically when the "useAutomaticTimezone" is set to "true". | `get, set` |
| `string` | [`ManualTimezone`](#manualtimezone)<br>Value when setting manually the timezone, i.e. "Europe/Berlin". | `get, set` |
| `TimeZoneInfo` | [`TimeZoneInfo`](#timezoneinfo)<br>Current user timezone object. | `get` |
| `string` | [`UseAutomaticTimezone`](#useautomatictimezone)<br>Set to "true" to use the browser/system timezone, "false" to set manually. Defaults to "true". | `get, set` |

## Details
### Summary
User timezone.

### Constructors
#### Timezone
```csharp
public Timezone()
```

### Properties
#### AutomaticTimezone
```csharp
public string AutomaticTimezone { get; set; }
```
##### Summary
This value is set automatically when the "useAutomaticTimezone" is set to "true".

#### ManualTimezone
```csharp
public string ManualTimezone { get; set; }
```
##### Summary
Value when setting manually the timezone, i.e. "Europe/Berlin".

#### UseAutomaticTimezone
```csharp
public string UseAutomaticTimezone { get; set; }
```
##### Summary
Set to "true" to use the browser/system timezone, "false" to set manually. Defaults to "true".

#### TimeZoneInfo
```csharp
public TimeZoneInfo TimeZoneInfo { get; }
```
##### Summary
Current user timezone object.

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
