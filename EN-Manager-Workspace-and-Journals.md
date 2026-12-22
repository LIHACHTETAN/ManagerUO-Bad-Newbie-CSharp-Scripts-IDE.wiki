[Українська](Manager-Workspace-and-Journals) · [Русский](RU-Manager-Workspace-and-Journals) · [English](EN-Manager-Workspace-and-Journals) · [Deutsch](DE-Manager-Workspace-and-Journals) · [Français](FR-Manager-Workspace-and-Journals) · [Italiano](IT-Manager-Workspace-and-Journals) · [Español](ES-Manager-Workspace-and-Journals) · [繁體中文](ZH-TW-Manager-Workspace-and-Journals) · [日本語](JA-Manager-Workspace-and-Journals) · [한국어](KO-Manager-Workspace-and-Journals)

# Manager: windows, journals and map

Manager and Full_Client share one game session. Closing the game window does not end it. Windows, selected panels, filters and drafts are saved in Game Manager. Restoring a draft never sends it automatically.

Game chat shows server messages, speech, yells, party, guild, alliance, whispers, emotes, spells, GM chat and global chat. Category checkboxes control which messages are visible. Global chat shows the channel and sender.

The script journal combines output, debugging and execution errors, including `UO.Print`, `UO.AddToSystemJournal` and `UO.AddToSystemJournalEx`. An active script session produces journal entries while the character is offline. Diagnostics for unfinished code live in IDE Problems.

In the Manager message box, `/`, `\` and `|` send to party, guild and alliance respectively. For example, `/2 hello` sends a private message to the second party member. Sending is available while the selected character is in the game.

Set the last-line count for each journal, for example 50 or 100. New lines replace the oldest. 0 disables extra trimming; the protective cap is 2000 lines per character. The all-character view also shows the last N lines, while character histories stay separate. Settings survive restart; no game-journal clearing command is sent.

The Manager map shows only the latest death point per character. The next death replaces the previous point. Switching profiles or layers and restarting do not restore older markers.

```csharp
UO.Print("Script started");
UO.AddToSystemJournal("Script journal message");
```

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [UO API](EN-UO-API-by-Topic)

<a name="manager-bad-newbie-defaults"></a>
## BadNewbie pane: independent settings

The BadNewbie pane is available in the Manager sidebar and workspace and can be detached into its own window. The selected profile has 22 independent settings, including ViewRange, AutoCloseDoors and IgnoreStaminaCheck. Editing and saving also work offline or with the module disabled.

These are engine defaults for future runs, separate from the client graphical Profile. Existing scripts keep their own values. The status shows whether the current session can accept the changes or they are saved for a future start. Revisions and cross-window updates prevent an older window from replacing newer data or another profile’s data.

Portable storage: `Game Manager/BadNewbie/<profileGuidN>.json`. At startup only an existing saved file overrides defaults; without it the engine retains its own defaults. Script commands are documented in [execution settings](EN-Script-Gameplay-Settings).
