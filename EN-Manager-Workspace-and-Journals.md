[Українська](Manager-Workspace-and-Journals) · [Русский](RU-Manager-Workspace-and-Journals) · [English](EN-Manager-Workspace-and-Journals) · [Deutsch](DE-Manager-Workspace-and-Journals) · [Français](FR-Manager-Workspace-and-Journals) · [Italiano](IT-Manager-Workspace-and-Journals) · [Español](ES-Manager-Workspace-and-Journals) · [繁體中文](ZH-TW-Manager-Workspace-and-Journals) · [日本語](JA-Manager-Workspace-and-Journals) · [한국어](KO-Manager-Workspace-and-Journals)

# Manager: windows, journals and map

Manager, Full_Client and Client share one game session. Closing the game window does not end it. Windows, selected panels, filters and drafts are saved in Game Manager. Restoring a draft never sends it automatically.

Game chat contains server messages, speech, yell, party, guild and alliance, with category checkboxes. The script journal combines output, debugging and execution errors, including UO.Print, UO.AddToSystemJournal and UO.AddToSystemJournalEx. Diagnostics for unfinished code while editing remain in IDE Problems.

Set the last-line count for each journal, for example 50 or 100. New lines replace the oldest. 0 disables extra trimming; the protective cap is 2000 lines per character. The all-character view also shows the last N lines, while character histories stay separate. Settings survive restart; no game-journal clearing command is sent.

The Manager map shows only the latest death point per character. The next death replaces the previous point. Switching profiles or layers and restarting do not restore older markers.

```csharp
UO.Print("Script started");
UO.AddToSystemJournal("Script journal message");
```

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [UO API](EN-UO-API-by-Topic)
