# UO.OpenIDE

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Opens the graphic editor Basic IDE.

## Exact syntax

```text
UO.OpenIDE() -> Unit
UO.OpenIDE(filePath:Any) -> Unit
```

## Parameters

- `filePath` — Optional path. Blank/whitespace—open the editor without selecting a file; relative is resolved from _manager.AutoloadPath, absolute is preserved.

## Returns

Unit - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- Bridge.OpenIDE prepares requested path, then Invoke calls YokoScriptEditorGump.Open(_world,requested). The script from the file is not run by the OpenIDE command.
- The editor is a graphical window, not an external application Launch. Reading/displaying the file depends on the existence of the path and editor logic.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. OpenIDE

Opens the graphic editor Basic IDE.

Bridge.OpenIDE prepares requested path, then Invoke calls YokoScriptEditorGump.Open(_world,requested). The script from the file is not run by the OpenIDE command.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `OpenIDE`.

#### 2. OpenIDE

Bridge.OpenIDE prepares requested path, then Invoke calls YokoScriptEditorGump.Open(_world,requested). The script from the file is not run by the OpenIDE command.

Unit - no value. Call on a separate line; completion does not confirm the server's action.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `OpenIDE`.

The editor is a graphical window, not an external application Launch. Reading/displaying the file depends on the existence of the path and editor logic.


## Examples

### Direct call

```vb
# Direct call
#
# Opens the graphic editor Basic IDE.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Opens the graphic editor Basic IDE.

    # Opens the graphic editor Basic IDE.
    UO.OpenIDE()
End Sub
```

**Parameter and execution notes:**

- Opens the graphic editor Basic IDE.

### Explicit option

```vb
# Explicit option
#
# Opens the graphic editor Basic IDE.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Bridge.OpenIDE prepares requested path, then Invoke calls
    # YokoScriptEditorGump.Open(_world,requested). The script from the file is not run by the OpenIDE command.

    # Bridge.OpenIDE prepares requested path, then Invoke calls YokoScriptEditorGump.Open(_world,requested). The script from the file is not run by the OpenIDE command.
    UO.OpenIDE("Example.bas")
End Sub
```

**Parameter and execution notes:**

- Bridge.OpenIDE prepares requested path, then Invoke calls YokoScriptEditorGump.Open(_world,requested). The script from the file is not run by the OpenIDE command.

### Complete helper function

```vb
# Complete helper function
#
# Opens the graphic editor Basic IDE.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # The editor is a graphical window, not an external application Launch. Reading/displaying a file depends on
    # existence of path and editor logic.

    # The editor is a graphical window, not an external application Launch. Reading/displaying the file depends on the existence of the path and editor logic.
    Dim path = "C:\UO Scripts\Example.bas"
    UO.OpenIDE(path)
End Sub
```

**Parameter and execution notes:**

- The editor is a graphical window, not an external application Launch. Reading/displaying the file depends on the existence of the path and editor logic.

---

[ru](API-UO-OpenIDE) · [en](API-UO-OpenIDE-en) · [uk](API-UO-OpenIDE-uk) · [de](API-UO-OpenIDE-de) · [fr](API-UO-OpenIDE-fr) · [it](API-UO-OpenIDE-it) · [es](API-UO-OpenIDE-es) · [zh-tw](API-UO-OpenIDE-zh-tw) · [ja](API-UO-OpenIDE-ja) · [ko](API-UO-OpenIDE-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
