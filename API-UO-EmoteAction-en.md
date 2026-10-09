# UO.EmoteAction

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Sends the string name of the character's action/animation to GameActions.EmoteAction.

## Exact syntax

```text
UO.EmoteAction(action:Any) -> Unit
```

## Parameters

- `action` — Action name, such as bow or salute; converted to String. Action recognition is performed by GameActions.

## Returns

Unit - There is no return value.

## Behavior

- This is a character action, not printing a phrase into a magazine. The command does not return a server confirmation and does not wait for animation.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteLegacyManualAlias

Sends the string name of the character's action/animation to GameActions.EmoteAction. At this stage `EmoteAction` are called. This is a character action, not printing a phrase into a magazine. The command does not return a server confirmation and does not wait for animation.

```csharp
case "emoteaction": bridge.EmoteAction(Text(0)); break;
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteLegacyManualAlias`.

#### 2. EmoteAction

The `EmoteAction` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public void EmoteAction(string action) => Invoke(() => GameActions.EmoteAction(action ?? string.Empty));
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `EmoteAction`.

Result of the external command: Unit - no return value.


## Examples

### Bow

```vb
# Bow
#
# Sends the string name of the character's action/animation to GameActions.EmoteAction.
#
# Unit - There is no return value.

SUB Main()
    # The action name bow is passed.

    # The action name bow is passed.
    UO.EmoteAction('bow')
END SUB
```

**Parameter and execution notes:**

- The action name bow is passed.

### Greetings

```vb
# Greetings
#
# Sends the string name of the character's action/animation to GameActions.EmoteAction.
#
# Unit - There is no return value.

SUB Main()
    # The action name salute is passed.

    # The action name salute is passed.
    UO.EmoteAction('salute')
END SUB
```

**Parameter and execution notes:**

- The action name salute is passed.

### Name from variable

```vb
# Name from variable
#
# Sends the string name of the character's action/animation to GameActions.EmoteAction.
#
# Unit - There is no return value.

SUB Main()
    # The string action is passed without assigning an object target.

    # The string action is passed without assigning an object target.
    VAR action = 'bow'
    UO.EmoteAction(action)
END SUB
```

**Parameter and execution notes:**

- The string action is passed without assigning an object target.

---

[ru](API-UO-EmoteAction) · [en](API-UO-EmoteAction-en) · [uk](API-UO-EmoteAction-uk) · [de](API-UO-EmoteAction-de) · [fr](API-UO-EmoteAction-fr) · [it](API-UO-EmoteAction-it) · [es](API-UO-EmoteAction-es) · [zh-tw](API-UO-EmoteAction-zh-tw) · [ja](API-UO-EmoteAction-ja) · [ko](API-UO-EmoteAction-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
