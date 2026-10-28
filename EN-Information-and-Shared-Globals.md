[Українська](Information-and-Shared-Globals) · [Русский](RU-Information-and-Shared-Globals) · [English](EN-Information-and-Shared-Globals) · [Deutsch](DE-Information-and-Shared-Globals) · [Français](FR-Information-and-Shared-Globals) · [Italiano](IT-Information-and-Shared-Globals) · [Español](ES-Information-and-Shared-Globals) · [繁體中文](ZH-TW-Information-and-Shared-Globals) · [日本語](JA-Information-and-Shared-Globals) · [한국어](KO-Information-and-Shared-Globals)

# Info / Hide / Mount / Global

Invocation origin controls presentation: graphical chat commands and bound console commands open a table with fields, values, Ctrl+C and scrolling. Ordinary C# scripts receive report strings without windows or target cursors, even with an open game window. Only client-known data is available.

Parameterless Info and InfoTile arm a target in graphical chat. In a script, Info() reads the last object target or the player; InfoTile() reads the land under the player. Explicit serial, type and coordinates query the chosen object or tile. The third argument of InfoTile(x,y,map) is a map number.

Hide hides a loaded object locally without using Hiding. Resend/Resync clears this local hiding and restores the previous drawing state of loaded objects, including after repeated Hide. Object data is retained; the server Hidden flag is unchanged.

Mount and Dismount send a protocol use-object request without a manual double-click or the war-mode attack policy. The int result is the current Mount-layer item serial, not a success flag. Server confirmation is asynchronous: Mount may still return 0 and Dismount may return the serial before removal is confirmed. Read ObjAtLayer("Mount") after the server reply.

`UO.SetGlobal` and `UO.GetGlobal` share one namespace across all scripts and profiles in the same portable installation, including online Manager/Full Client/Client sessions and the offline IDE. C# locals, fields and constants remain in their own scope and run; they do not automatically become shared keys. Stored values are strings; an absent key returns `"N/A"`. Keys are case sensitive; `region` overloads identify a `region/name` pair. The common `Manager/Game Manager/CSharp/globals.json` file is read fresh under a process-shared lock and survives restart. Shared forms explicitly alias this same store. The `Globals` view refreshes shared values independently of script execution, including in the offline IDE.

This complete `shared-status.csx` example writes a shared key and reads it back. The `status` variable belongs to this C# code; the `manual.example.status` key is available to other scripts and profiles.

~~~csharp
string status = "ready";
UO.SetGlobal("manual.example.status", status);
UO.Print(UO.GetGlobal("manual.example.status"));
~~~

Configure the prefix in C# Scripts IDE; # below is an example. Separate parameters with spaces; quotes keep text in one argument. id means serial and type means graphic. xy x y [z] selects the first loaded object at the point; type alone resolves the first matching loaded object. The third argument of InfoTile(x,y,map) is a map number, not Z.

InfoGump() reads the latest active server dialog or local client window. Supply an ID or index to choose one; last, LastGump and Last Gump mean the latest window. InfoGumps returns the list. Inspector windows are excluded. Only graphical commands open an inspector table.

- [UO.Info](EN-API-UO-Info)
- [UO.InfoTile](EN-API-UO-InfoTile)
- [UO.InfoGump](EN-API-UO-InfoGump)
- [UO.InfoGumps](EN-API-UO-InfoGumps)
- [UO.InfoColor](EN-API-UO-InfoColor)
- [UO.InfoFindList](EN-API-UO-InfoFindList)
- [UO.Hide](EN-API-UO-Hide)
- [UO.Mount](EN-API-UO-Mount)
- [UO.Dismount](EN-API-UO-Dismount)
- [UO.SetGlobal](EN-API-UO-SetGlobal)
- [UO.GetGlobal](EN-API-UO-GetGlobal)
- [UO.SetGlobalShared](EN-API-UO-SetGlobalShared)
- [UO.GetGlobalShared](EN-API-UO-GetGlobalShared)
