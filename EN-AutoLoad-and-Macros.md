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

<a name="autoload-launch-rules"></a>
## AutoLoad launch rules

Regular runs and AutoLoad can reuse a verified compiled script when its code and dependencies are unchanged. Save the file after editing so the next run from disk picks up the new code.

The three checkboxes in the Manager profile and the Full client's C# Scripts IDE options control AutoLoad starts for the selected character. Regular starts from the Scripts panel and the editor's Run button use their own execution settings.

- **Run only one AutoLoad procedure at a time.** While an AutoLoad procedure for the character is preparing, running, paused or stopping, new AutoLoad starts are skipped.
- **Run only one named AutoLoad procedure per file.** While a named procedure from a file is preparing, running, paused or stopping, another named AutoLoad start from that file is skipped. Procedures from different files can run together when the first checkbox is off.
- **Skip repeat starts of the same procedure.** This is on by default. It skips repeat requests for the same file and procedure during preparation. A second concurrent start of a procedure that is already running, paused or stopping is skipped in either position of this checkbox.

When the first two checkboxes are off, different named procedures in the same file can run together. A skipped request is discarded immediately. Press the shortcut or button again after the procedure or file is free. To explicitly stop a procedure, use Stop or [`UO.Terminate`](EN-UO-Commands-23#entry-api-uo-terminate).

## Example AutoLoad

```csharp
UO.Print("AutoLoad started");
await WaitAsync(100);
```

The script ends after the last statement. To save background execution, write a loop with a wait and termination conditions. Stopping a profile and Stop cancel its execution.

## Saving and reloading

Saving does not restart an active script. The next file start from Manager and selected AutoLoad commands read the saved code from disk. Run in the editor uses the current document text.

Reload stops previous executions of the selected AutoLoad only and waits for their cleanup while the game view and Manager remain responsive. Another click during reloading reports that the operation is still busy. Other files and profiles keep running.

If the previous code has not finished after 15 seconds, an error replaces indefinite Loading. Pass Cancellation to asynchronous waits, let cleanup finish, then retry Reload. A replacement never overlaps the old execution. Compilation errors include diagnostics; after correcting them, save and retry Reload.

```csharp
await Task.Delay(100, Cancellation);
```
