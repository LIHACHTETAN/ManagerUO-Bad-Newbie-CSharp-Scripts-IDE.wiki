[Українська](AutoLoad-and-Macros) · [Русский](RU-AutoLoad-and-Macros) · [English](EN-AutoLoad-and-Macros) · [Deutsch](DE-AutoLoad-and-Macros) · [Français](FR-AutoLoad-and-Macros) · [Italiano](IT-AutoLoad-and-Macros) · [Español](ES-AutoLoad-and-Macros) · [繁體中文](ZH-TW-AutoLoad-and-Macros) · [日本語](JA-AutoLoad-and-Macros) · [한국어](KO-AutoLoad-and-Macros)

# AutoLoad and manager

Work scripts have the extension `.csx`.

```text
Full_Client/
  Autoload/
    Autoload.csx
    Scripts/
      Hello.csx
      Position.csx
```

In the standalone Full client, the selected AutoLoad is saved in the character profile. In the manager, the list of Scripts is stored in a specific profile. Adding a file to the editor does not in itself write it into the next run set.

The script is executed in the session to which the profile belongs. Closing the game view or IDE should not mix up the state of different characters.

## Example AutoLoad

```csharp
UO.Print("AutoLoad started");
await WaitAsync(100);
```

The script ends after the last statement. To save background execution, write a loop with a wait and termination conditions. Stopping a profile and Stop cancel its execution.
