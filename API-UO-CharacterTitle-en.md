# UO.CharacterTitle

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads the character's title.

## Exact syntax

```text
UO.CharacterTitle() -> String
```

## Parameters

No parameters.

## Returns

String is a title known to the client. An empty string means an empty/unknown value or no object. This is not serial and not the profile path. The game name/title is not translated according to the IDE language.

## Behavior

- Already received local data is read. The request does not open status and does not force the server to send an update. After death, map transition, or object deletion, the values ​​may change between two calls.
- These are read functions: assigning the result to a variable saves the snapshot. It does not change the character's characteristics. Names are case insensitive; use exactly the form shown with the required number of arguments.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. RegisterCharacterGetterAliases

Reads the character's title. Already received local data is read. The request does not open status and does not force the server to send an update. After death, map transition, or object deletion, the values ​​may change between two calls. These are read functions: assigning the result to a variable saves the snapshot. It does not change the character's characteristics. Names are case insensitive; use exactly the form shown with the required number of arguments.

```csharp
void AddInteger(Func<int> getter, params string[] names)
            {
                foreach (string shortName in names)
                {
                    string name = "UO." + shortName;
                    if (!metadata.NativeSubrutineExists(name, 0))
                        metadata.Add(new NativeSubrutineDefinition(name, getter));
                    if (!metadata.IntrinsicVariableExists(name))
                        metadata.AddIntrinsicVariable(new NativeSubrutineDefinition(name, getter));
                }
            }

void AddText(Func<string> getter, params string[] names)
            {
                foreach (string shortName in names)
                {
                    string name = "UO." + shortName;
                    if (!metadata.NativeSubrutineExists(name, 0))
                        metadata.Add(new NativeSubrutineDefinition(name, getter));
                    if (!metadata.IntrinsicVariableExists(name))
                        metadata.AddIntrinsicVariable(new NativeSubrutineDefinition(name, getter));
                }
            }

AddText(() => bridge.CharacterTitle, "CharTitle", "CharacterTitle");
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `RegisterCharacterGetterAliases`.

#### 2. Invoke

Reads the character's title. String is a title known to the client. An empty string means an empty/unknown value or no object. This is not serial and not the profile path. The game name/title is not translated according to the IDE language.

```csharp
public string CharacterTitle => Invoke(() => CurrentPlayer?.Title ?? string.Empty);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `Invoke`.

Result of the external team: String is a title known to the client. An empty string means an empty/unknown value or no object. This is not serial and not the profile path. The game name/title is not translated according to the IDE language.


## Examples

### Show text after login

```vb
# Show text after login
#
# Reads the character's title.
#
# String is a title known to the client. An empty string means an empty/unknown value or no
# object. This is not serial and not the profile path. The game name/title is not translated
# according to the IDE language.

SUB Main()
    # There are no parameters: read self.
    # The empty string is handled explicitly; this is not the text "0".

    # There are no parameters: read self.
    VAR text = UO.CharacterTitle()
    IF text <> '' THEN
        UO.Print(text)
    ELSE
        UO.Print('Text is unavailable')
    END IF
END SUB
```

**Parameter and execution notes:**

- There are no parameters: read self.
- The empty string is handled explicitly; this is not the text "0".

### Add text to log message

```vb
# Add text to log message
#
# Reads the character's title.
#
# String is a title known to the client. An empty string means an empty/unknown value or no
# object. This is not serial and not the profile path. The game name/title is not translated
# according to the IDE language.

SUB Main()
    # Your character is read, the value is stored as a line.
    # The + operator joins strings; STR is not needed for this result.

    # Your character is read, the value is stored as a line.
    VAR text = UO.CharacterTitle()
    UO.Print('Player титул: ' + text)
END SUB
```

**Parameter and execution notes:**

- Your character is read, the value is stored as a line.
- The + operator joins strings; STR is not needed for this result.

### Compare two photos

```vb
# Compare two photos
#
# Reads the character's title.
#
# String is a title known to the client. An empty string means an empty/unknown value or no
# object. This is not serial and not the profile path. The game name/title is not translated
# according to the IDE language.

SUB Main()
    # Both calls refer to self; WAIT sets the pause 1000 ms.
    # The difference may mean updating data or leaving the world. The example does not change the
    # name or title.

    # Both calls refer to self; WAIT sets the pause 1000 ms.
    VAR previous = UO.CharacterTitle()
    WAIT(1000)
    VAR current = UO.CharacterTitle()
    IF previous <> current THEN
        UO.Print('Updated text: ' + current)
    END IF
END SUB
```

**Parameter and execution notes:**

- Both calls refer to self; WAIT sets the pause 1000 ms.
- The difference may mean updating data or leaving the world. The example does not change the name or title.

---

[ru](API-UO-CharacterTitle) · [en](API-UO-CharacterTitle-en) · [uk](API-UO-CharacterTitle-uk) · [de](API-UO-CharacterTitle-de) · [fr](API-UO-CharacterTitle-fr) · [it](API-UO-CharacterTitle-it) · [es](API-UO-CharacterTitle-es) · [zh-tw](API-UO-CharacterTitle-zh-tw) · [ja](API-UO-CharacterTitle-ja) · [ko](API-UO-CharacterTitle-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
