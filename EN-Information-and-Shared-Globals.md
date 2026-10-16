[Українська](Information-and-Shared-Globals) · [Русский](RU-Information-and-Shared-Globals) · [English](EN-Information-and-Shared-Globals) · [Deutsch](DE-Information-and-Shared-Globals) · [Français](FR-Information-and-Shared-Globals) · [Italiano](IT-Information-and-Shared-Globals) · [Español](ES-Information-and-Shared-Globals) · [繁體中文](ZH-TW-Information-and-Shared-Globals) · [日本語](JA-Information-and-Shared-Globals) · [한국어](KO-Information-and-Shared-Globals)

# Info / Hide / Mount / Global

Info queries return their data to the script. With an attached game window they additionally open a table with field names, separate values, dividers, selection, Ctrl+C and scrolling. No graphical controls are created without a renderer. Reports cover data available to the client; private server state is unavailable.

Info inspects an item or mobile; InfoTile inspects land/statics; InfoGump inspects a selected server window; InfoGumps lists active server windows. Without arguments Info and InfoTile request a graphical target. Headless scripts must supply an explicit serial or coordinates; the parameterless return string is a target prompt, not the later selected report.

Hide changes local visibility of a loaded object. It does not invoke the Hiding skill. Hiding the player is refused. No arguments request a target; a serial hides directly; type and coordinates select a matching object.

Mount and Dismount send a protocol use-object request without a manual double-click or the war-mode attack policy. The int result is the current Mount-layer item serial, not a success flag. Server confirmation is asynchronous: Mount may still return 0 and Dismount may return the serial before removal is confirmed. Read ObjAtLayer("Mount") after the server reply.

SetGlobal and GetGlobal share one namespace across every script/profile, including separate Full Client and Client processes. Values are strings; an absent key returns "N/A". Keys are case sensitive; region overloads identify a region/name pair. Manager/Game Manager/CSharp/globals.json is read fresh under a process-shared lock and survives restart. Shared forms explicitly alias this same store.

Configure the prefix in C# Scripts IDE; # below is an example. Separate parameters with spaces; quotes keep text in one argument. id means serial and type means graphic. xy x y [z] selects the first loaded object at the point; type alone resolves the first matching loaded object. The third argument of InfoTile(x,y,map) is a map number, not Z.

InfoGump() and chat InfoGump last / Info Gump Last Gump read the latest active server window. An explicit ID selects a particular window. Inspector windows do not replace the latest server gump. InfoGumps returns the list and displays it when a renderer is attached.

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
