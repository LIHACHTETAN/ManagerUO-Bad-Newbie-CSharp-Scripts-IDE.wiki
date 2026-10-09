# UO.UseVirtue

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Requests the application of virtue.

## Exact syntax

```text
UO.UseVirtue(VirtueName:Any) -> Any
```

## Parameters

- `VirtueName` — The name honor/sacrifice/valor/compassion/honesty/humility/justice/spirituality is case insensitive, with outer spaces removed, or decimal-text ID 1..8.

## Returns

Integer Boolean: 1 - valid ID 1..8 sent via Send_InvokeVirtueRequest; 0 - unknown name/invalid ID. This is not confirmation of the server effect.

## Behavior

- The names correspond to ID: Honor=1, Sacrifice=2, Valor=3, Compassion=4, Honesty=5, Humility=6, Justice=7, Spirituality=8. Numeric parsing This function uses int.TryParse, not 0x conversion.
- The team itself does not set a follow-up goal or check virtue points/availability; this is determined by the server.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Requests the application of virtue.

The names correspond to ID: Honor=1, Sacrifice=2, Valor=3, Compassion=4, Honesty=5, Humility=6, Justice=7, Spirituality=8. Numeric parsing This function uses int.TryParse, not 0x conversion.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. UseVirtue

The names correspond to ID: Honor=1, Sacrifice=2, Valor=3, Compassion=4, Honesty=5, Humility=6, Justice=7, Spirituality=8. Numeric parsing This function uses int.TryParse, not 0x conversion.

Integer Boolean: 1 - valid ID 1..8 sent via Send_InvokeVirtueRequest; 0 - unknown name/invalid ID. This is not confirmation of the server effect.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `UseVirtue`.

The team itself does not set a follow-up goal or check virtue points/availability; this is determined by the server.


## Examples

### Direct call

```vb
# Direct call
#
# Requests the application of virtue.
#
# Integer Boolean: 1 - valid ID 1..8 sent via Send_InvokeVirtueRequest; 0 —
# unknown name/invalid ID. This is not confirmation of the server effect.

Sub Main()
    # Requests the application of virtue.

    # Requests the application of virtue.
    UO.Print(UO.UseVirtue("Honor"))
End Sub
```

**Parameter and execution notes:**

- Requests the application of virtue.

### Explicit option

```vb
# Explicit option
#
# Requests the application of virtue.
#
# Integer Boolean: 1 - valid ID 1..8 sent via Send_InvokeVirtueRequest; 0 —
# unknown name/invalid ID. This is not confirmation of the server effect.

Sub Main()
    # The names correspond to ID: Honor=1, Sacrifice=2, Valor=3, Compassion=4, Honesty=5, Humility=6,
    # Justice=7, Spirituality=8. Numeric parsing this function uses int.TryParse, not
    # 0x conversion.

    # The names correspond to ID: Honor=1, Sacrifice=2, Valor=3, Compassion=4, Honesty=5, Humility=6, Justice=7, Spirituality=8. Numeric parsing This function uses int.TryParse, not 0x conversion.
    UO.Print(UO.UseVirtue("1"))
End Sub
```

**Parameter and execution notes:**

- The names correspond to ID: Honor=1, Sacrifice=2, Valor=3, Compassion=4, Honesty=5, Humility=6, Justice=7, Spirituality=8. Numeric parsing This function uses int.TryParse, not 0x conversion.

### Complete helper function

```vb
# Complete helper function
#
# Requests the application of virtue.
#
# Integer Boolean: 1 - valid ID 1..8 sent via Send_InvokeVirtueRequest; 0 —
# unknown name/invalid ID. This is not confirmation of the server effect.

Sub Main()
    # The team itself does not set a follow-up goal or check virtue points/availability; this is
    # defines the server.

    # The team itself does not set a follow-up goal or check virtue points/availability; this is determined by the server.
    Dim accepted = UO.UseVirtue("Honor")
    If accepted Then
        UO.Print("Virtue request sent")
    End If
End Sub
```

**Parameter and execution notes:**

- The team itself does not set a follow-up goal or check virtue points/availability; this is determined by the server.

---

[ru](API-UO-UseVirtue) · [en](API-UO-UseVirtue-en) · [uk](API-UO-UseVirtue-uk) · [de](API-UO-UseVirtue-de) · [fr](API-UO-UseVirtue-fr) · [it](API-UO-UseVirtue-it) · [es](API-UO-UseVirtue-es) · [zh-tw](API-UO-UseVirtue-zh-tw) · [ja](API-UO-UseVirtue-ja) · [ko](API-UO-UseVirtue-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
