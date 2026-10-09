# UO.WaitGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Registers an ordered sequence of one-time button replies. Execution continues immediately; an absent window does not block the script for 30 seconds.

## Exact syntax

```text
UO.WaitGump(Value:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any, trigger13:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any, trigger13:Any, trigger14:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any, trigger13:Any, trigger14:Any, trigger15:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any, trigger13:Any, trigger14:Any, trigger15:Any, trigger16:Any) -> Unit
UO.WaitGump(triggerId:Integer) -> Unit
UO.WaitGump(triggerId:String) -> Unit
```

## Parameters

- `triggerId` — Integer ButtonID or numeric String. One string may contain a | or comma-separated sequence. Forms with 2..16 arguments accept a sequence, including arrays and nested sequences. All IDs are parsed before registration. An empty sequence, over 256 pending buttons in the client, or nesting beyond 32 levels raises an error without partial registration.
- `Value` — Sequence element: Integer ButtonID, numeric String, a |/comma-separated string, or an Array of these elements. Processed left to right under the triggerId bounds and rules. Value names the single Any parameter, which also accepts an array.
- `trigger1` — Sequence element: Integer ButtonID, numeric String, a |/comma-separated string, or an Array of these elements. Processed left to right under the triggerId bounds and rules. Value names the single Any parameter, which also accepts an array.
- `trigger2` — Sequence element: Integer ButtonID, numeric String, a |/comma-separated string, or an Array of these elements. Processed left to right under the triggerId bounds and rules. Value names the single Any parameter, which also accepts an array.
- `trigger3` — Sequence element: Integer ButtonID, numeric String, a |/comma-separated string, or an Array of these elements. Processed left to right under the triggerId bounds and rules. Value names the single Any parameter, which also accepts an array.
- `trigger4` — Sequence element: Integer ButtonID, numeric String, a |/comma-separated string, or an Array of these elements. Processed left to right under the triggerId bounds and rules. Value names the single Any parameter, which also accepts an array.
- `trigger5` — Sequence element: Integer ButtonID, numeric String, a |/comma-separated string, or an Array of these elements. Processed left to right under the triggerId bounds and rules. Value names the single Any parameter, which also accepts an array.
- `trigger6` — Sequence element: Integer ButtonID, numeric String, a |/comma-separated string, or an Array of these elements. Processed left to right under the triggerId bounds and rules. Value names the single Any parameter, which also accepts an array.
- `trigger7` — Sequence element: Integer ButtonID, numeric String, a |/comma-separated string, or an Array of these elements. Processed left to right under the triggerId bounds and rules. Value names the single Any parameter, which also accepts an array.
- `trigger8` — Sequence element: Integer ButtonID, numeric String, a |/comma-separated string, or an Array of these elements. Processed left to right under the triggerId bounds and rules. Value names the single Any parameter, which also accepts an array.
- `trigger9` — Sequence element: Integer ButtonID, numeric String, a |/comma-separated string, or an Array of these elements. Processed left to right under the triggerId bounds and rules. Value names the single Any parameter, which also accepts an array.
- `trigger10` — Sequence element: Integer ButtonID, numeric String, a |/comma-separated string, or an Array of these elements. Processed left to right under the triggerId bounds and rules. Value names the single Any parameter, which also accepts an array.
- `trigger11` — Sequence element: Integer ButtonID, numeric String, a |/comma-separated string, or an Array of these elements. Processed left to right under the triggerId bounds and rules. Value names the single Any parameter, which also accepts an array.
- `trigger12` — Sequence element: Integer ButtonID, numeric String, a |/comma-separated string, or an Array of these elements. Processed left to right under the triggerId bounds and rules. Value names the single Any parameter, which also accepts an array.
- `trigger13` — Sequence element: Integer ButtonID, numeric String, a |/comma-separated string, or an Array of these elements. Processed left to right under the triggerId bounds and rules. Value names the single Any parameter, which also accepts an array.
- `trigger14` — Sequence element: Integer ButtonID, numeric String, a |/comma-separated string, or an Array of these elements. Processed left to right under the triggerId bounds and rules. Value names the single Any parameter, which also accepts an array.
- `trigger15` — Sequence element: Integer ButtonID, numeric String, a |/comma-separated string, or an Array of these elements. Processed left to right under the triggerId bounds and rules. Value names the single Any parameter, which also accepts an array.
- `trigger16` — Sequence element: Integer ButtonID, numeric String, a |/comma-separated string, or an Array of these elements. Processed left to right under the triggerId bounds and rules. Value names the single Any parameter, which also accepts an array.

## Returns

Unit — no return value: neither success, the new value nor server acknowledgement.

## Behavior

- Requires an actual Activate button with the requested ButtonID; page switches and unrelated windows are skipped. Later IDs cannot bypass the first pending ID. At most one reply is made to each window per layout delivery. A rebuilt layout may reuse the same window object.
- Another WaitGump in the same script appends to its pending sequence. Search is not restricted by GumpID: use NumGumpButton or SendGumpSelect for precise selection. ButtonID=0 requires an actual Activate button with ID 0; it is not universal close.
- Normal procedure completion preserves pending actions. Owner cancellation or Terminate with its name removes its actions; TerminateAll clears every action, including those left by completed procedures. Changing worlds clears the queue. Actions are not saved in profiles.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. WaitGump

Registers a sequence of one-time responses to buttons. The script continues running immediately; the absence of a window does not cause a 30-second delay.

Registered forms:
```text
UO.WaitGump(triggerId:Integer) -> Unit
UO.WaitGump(triggerId:String) -> Unit
UO.WaitGump(Value:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any, trigger13:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any, trigger13:Any, trigger14:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any, trigger13:Any, trigger14:Any, trigger15:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any, trigger13:Any, trigger14:Any, trigger15:Any, trigger16:Any) -> Unit
```

Searches for a real button Activate with the desired ButtonID; Buttons for switching pages and windows without the required button are skipped. Subsequent ID do not bypass the first one waiting. For one markup delivery - no more than one response in one window. The updated markup can use the same window object.

Tested fragment C#:
```csharp
public void WaitGump(string triggerId)
        {
            string text = (triggerId ?? string.Empty).Trim();
            if (text.Contains('|') || text.Contains(','))
            {
                InjectionValue[] chain = text.Split(new[] { '|', ',' }, StringSplitOptions.RemoveEmptyEntries)
                    .Select(value => new InjectionValue(value.Trim())).ToArray();
                CompactWaitGump(chain);
                return;
            }
            WaitGump(NumberConversions.ToInt(triggerId));
        }
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `WaitGump`.

#### 2. WaitGump

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

The next WaitGump of the same script completes its pending sequence. Search is not limited to GumpID: for precise selection use NumGumpButton or SendGumpSelect. ButtonID=0 will only work with an existing button Activate with ID 0; This is not a universal closure.

Tested fragment C#:
```csharp
public void WaitGump(int triggerId)
        {
            if (bridge is IApiGumpAutomation automation) automation.QueueGumpButtons(new[] { triggerId });
            else bridge.WaitGumpSelect(triggerId, 30_000);
        }
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `WaitGump`.

#### 3. ExecuteClientApiCompatibility

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

Normal completion of the procedure saves the wait. Canceling the owner or Terminate with his name removes his expectations; TerminateAll deletes everything, including those remaining after completion of procedures. Changing the world clears the queue. Expectations are not saved to the profile.

Tested fragment C#:
```csharp
case "waitgump": CompactWaitGump(arguments); return InjectionValue.Unit;
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 4. Register

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

Normal completion of the procedure saves the wait. Canceling the owner or Terminate with his name removes his expectations; TerminateAll deletes everything, including those remaining after completion of procedures. Changing the world clears the queue. Expectations are not saved to the profile.

Tested fragment C#:
```csharp

            metadata.Add(new NativeSubrutineDefinition("UO.WaitGump", (Action<int>)WaitGump));
            metadata.Add(new NativeSubrutineDefinition("UO.WaitGump", (Action<string>)WaitGump));
            for (int arity = 2; arity <= 16; arity++)
            {
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `Register`.

#### 5. Register

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

Normal completion of the procedure saves the wait. Canceling the owner or Terminate with his name removes his expectations; TerminateAll deletes everything, including those remaining after completion of procedures. Changing the world clears the queue. Expectations are not saved to the profile.

Tested fragment C#:
```csharp
            metadata.Add(new NativeSubrutineDefinition("UO.WaitGump", (Action<int>)WaitGump));
            metadata.Add(new NativeSubrutineDefinition("UO.WaitGump", (Action<string>)WaitGump));
            for (int arity = 2; arity <= 16; arity++)
            {
                int capturedArity = arity;
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `Register`.

#### 6. Register

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

Normal completion of the procedure saves the wait. Canceling the owner or Terminate with his name removes his expectations; TerminateAll deletes everything, including those remaining after completion of procedures. Changing the world clears the queue. Expectations are not saved to the profile.

Tested fragment C#:
```csharp
                string[] names = Enumerable.Range(1, capturedArity).Select(i => $"trigger{i}").ToArray();
                metadata.Add(new NativeSubrutineDefinition("UO.WaitGump", capturedArity,
                    values =>
                    {
                        CompactWaitGump(values);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `Register`.

#### 7. CompactWaitGump

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

Normal completion of the procedure saves the wait. Canceling the owner or Terminate with his name removes his expectations; TerminateAll deletes everything, including those remaining after completion of procedures. Changing the world clears the queue. Expectations are not saved to the profile.

Tested fragment C#:
```csharp
private int CompactWaitGump(InjectionValue[] values)
        {
            if (values == null || values.Length == 0)
                throw new NativeSubrutineException("UO.WaitGump requires at least one trigger/button id.");

            if (bridge is IApiGumpAutomation automation)
            {
                var buttons = new List<int>();
                CollectGumpButtons(values, buttons);
                automation.QueueGumpButtons(buttons.ToArray());
                return 1;
            }

            foreach (InjectionValue value in values)
            {
                if (value.Kind == InjectionValueKind.Array)
                {
                    if (CompactWaitGump(value.Array) == 0)
                        return 0;
                    continue;
                }

                if (value.Kind == InjectionValueKind.String
                    && ((value.String ?? string.Empty).Contains('|') || (value.String ?? string.Empty).Contains(',')))
                {
                    InjectionValue[] nested = (value.String ?? string.Empty)
                        .Split(new[] { '|', ',' }, StringSplitOptions.RemoveEmptyEntries)
                        .Select(part => new InjectionValue(part.Trim())).ToArray();
                    if (CompactWaitGump(nested) == 0)
                        return 0;
                    continue;
                }

                int triggerId = NumberConversions.ToInt(value);
                if (bridge.WaitGumpSelect(triggerId, 30_000) == 0)
                    return 0;
            }
            return 1;
        }
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `CompactWaitGump`.

#### 8. WaitGumpSelect

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

Normal completion of the procedure saves the wait. Canceling the owner or Terminate with his name removes his expectations; TerminateAll deletes everything, including those remaining after completion of procedures. Changing the world clears the queue. Expectations are not saved to the profile.

Tested fragment C#:
```csharp
public int WaitGumpSelect(int triggerId, int timeoutMs)
        {
            HashSet<Gump> existing = Invoke(() => ServerGumpsUnsafe().ToHashSet());
            DateTime timeout = DateTime.UtcNow.AddMilliseconds(Math.Max(0, timeoutMs));
            do
            {
                int sent = Invoke(() => SendGumpButtonUnsafe(ServerGumpsUnsafe().FirstOrDefault(g => !existing.Contains(g)), triggerId, string.Empty));
                if (sent != 0)
                    return 1;
                if (DateTime.UtcNow >= timeout)
                    break;
                Wait(50);
            }
            while (true);
            Error($"UO.WaitGump: timeout waiting to select button {triggerId}");
            return 0;
        }
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `WaitGumpSelect`.

Unit - returns nothing: neither success, nor a new value, nor server confirmation.


## Examples

### One reply

```vb
# One reply
#
# Registers an ordered sequence of one-time button replies. Execution continues immediately; an
# absent window does not block the script for 30 seconds.
#
# Unit — no return value: neither success, the new value nor server acknowledgement.

SUB Main()
    # 100 is the reply ButtonID. WaitGump registers it before UseObject; continued script execution
    # does not mean that the server has acknowledged the reply.

    UO.WaitGump(100)
    UO.UseObject('0x40001234')
END SUB
```

**Parameter and execution notes:**

- 100 is the reply ButtonID. WaitGump registers it before UseObject; continued script execution does not mean that the server has acknowledged the reply.

### Multiple stages

```vb
# Multiple stages
#
# Registers an ordered sequence of one-time button replies. Execution continues immediately; an
# absent window does not block the script for 30 seconds.
#
# Unit — no return value: neither success, the new value nor server acknowledgement.

SUB Main()
    # 7, 22 and 1 are ButtonIDs of successive forms, checked in that order. The argument count does
    # not specify a delay; the call registers the complete sequence.

    UO.WaitGump(7,22,1)
    UO.UseObject('0x40001234')
END SUB
```

**Parameter and execution notes:**

- 7, 22 and 1 are ButtonIDs of successive forms, checked in that order. The argument count does not specify a delay; the call registers the complete sequence.

### Cancel pending actions

```vb
# Cancel pending actions
#
# Registers an ordered sequence of one-time button replies. Execution continues immediately; an
# absent window does not block the script for 30 seconds.
#
# Unit — no return value: neither success, the new value nor server acknowledgement.

SUB Main()
    # The string 7|22|1 defines the same sequence. TerminateAll then clears every pending gump
    # action and stops every procedure; its effect is global.

    UO.WaitGump('7|22|1')
    UO.TerminateAll()
END SUB
```

**Parameter and execution notes:**

- The string 7|22|1 defines the same sequence. TerminateAll then clears every pending gump action and stops every procedure; its effect is global.

---

[ru](API-UO-WaitGump) · [en](API-UO-WaitGump-en) · [uk](API-UO-WaitGump-uk) · [de](API-UO-WaitGump-de) · [fr](API-UO-WaitGump-fr) · [it](API-UO-WaitGump-it) · [es](API-UO-WaitGump-es) · [zh-tw](API-UO-WaitGump-zh-tw) · [ja](API-UO-WaitGump-ja) · [ko](API-UO-WaitGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
