[Українська](Home) · [Русский](RU-Home) · [English](EN-Home) · [Deutsch](DE-Home) · [Français](FR-Home) · [Italiano](IT-Home) · [Español](ES-Home) · [繁體中文](ZH-TW-Home) · [日本語](JA-Home) · [한국어](KO-Home)

# ManagerUO — Bad Newbie & C# Scripts IDE

[ManagerUO V70.0.2 Rev 14](EN-Rev14-Guide)


## Getting started

- [Installation and composition](EN-Installation)
- [First C#-script](EN-CSharp-Quick-Start)
- [Editor and tips](EN-CSharp-IDE)
- [C# language and standard library](EN-CSharp-Language-Manual)
- [AutoLoad and manager](EN-AutoLoad-and-Macros)
<!-- UO-HOME-NAV -->
- [UO commands by task](EN-UO-API-by-Topic) — Movement, targeting, the journal and other tasks.
- [UO commands A–Z](EN-Runtime-API-Alphabetical-Index) — Look up a command by its exact name.
- [Examples](EN-Examples-and-Recipes)

## Client and game world

- [BadNewbie](EN-Bad-Newbie-Features)
- [Profiles and Settings](EN-Settings-and-Profiles)
- [Catalogs and directories](EN-Reference-Catalogs)
- [Multilingual Game Guides](EN-Languages)

## Complete reference book of designs

[Complete reference of C#](EN-CSharp-Complete-Reference) constructs - keywords, operators and directives with separate complete examples.

- [EnhancedMap: server, participants and shared map](EN-Settings-Enhanced-Map)






[Info / Hide / Mount / Global](EN-Information-and-Shared-Globals)

[Command modes and offline IDE](EN-Command-Modes-and-Offline-IDE)
<!-- EXECUTION-OWNERSHIP -->

## Execution state and gameplay settings

The setting belongs to this script execution. A new run copies the independent engine/chat defaults once, not the graphical Profile. A script setter changes neither the GUI nor other runs already executing. Named objects, types, equipment sets, Ignore lists and globals deliberately retain their documented shared scope.

A standalone chat command changes the lasting engine context: later commands read that value and new runs copy it. Existing runs keep their own values. Chat automation has its own controller and keeps operating after the command returns; GUI automation uses separate settings.

The graphical C# IDE checkbox controls the editor, not engine execution. Explicit session-module permission in Manager is a separate control.

[Execution state and gameplay settings](EN-Script-Gameplay-Settings)

[Manager: windows, journals and map](EN-Manager-Workspace-and-Journals)

[Manager, client and script errors](EN-Errors)
[Working with a Manager session](EN-Session-Workflow)
