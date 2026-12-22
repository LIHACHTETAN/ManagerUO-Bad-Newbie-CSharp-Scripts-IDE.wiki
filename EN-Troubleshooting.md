[Українська](Troubleshooting) · [Русский](RU-Troubleshooting) · [English](EN-Troubleshooting) · [Deutsch](DE-Troubleshooting) · [Français](FR-Troubleshooting) · [Italiano](IT-Troubleshooting) · [Español](ES-Troubleshooting) · [繁體中文](ZH-TW-Troubleshooting) · [日本語](JA-Troubleshooting) · [한국어](KO-Troubleshooting)

# Troubleshooting

[Game sessions and reconnection](EN-Session-Workflow) · [Error numbers and troubleshooting](EN-Errors)

## The file won't run

Save it as `.csx`, run Validate and fix the Roslyn diagnostic. The code runs from top to bottom; class `Program` is not needed.

## No hints

Open the file as a C# script in C# Scripts IDE. Roslyn supplies completions and validation in Manager’s offline editor as well.

## Stop waiting for the operation to complete

Use `WaitAsync` and pass `Cancellation` to asynchronous operations. An arbitrary blocking third-party call is not required to support cancellation.

## Manager and standalone client are different

Check the selected profile, session and installation directories. Do not mix executable files of different assemblies. [Composition](EN-Installation)

<!-- MANAGER-WORKFLOW-REV10 -->

## Characters or files are missing from C# IDE

1. Open the IDE from the intended ManagerUO instance and select the correct profile. Verify that the session allows the C# module. The editor visibility checkbox controls the editor interface.
2. Check the profile's Autoload folder. ManagerUO saves a list of loaded files per profile in `Game Manager/ScriptWorkspaces`. Active runs and their status appear in the run list.
3. Check whether the character is connected. The offline editor supports editing and compiling. Game-world actions require an active game session.

[Profile settings](EN-Settings-and-Profiles) · [ManagerUO session workflow](EN-Session-Workflow)
