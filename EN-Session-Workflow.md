[Українська](Session-Workflow) · [Русский](RU-Session-Workflow) · [English](EN-Session-Workflow) · [Deutsch](DE-Session-Workflow) · [Français](FR-Session-Workflow) · [Italiano](IT-Session-Workflow) · [Español](ES-Session-Workflow) · [繁體中文](ZH-TW-Session-Workflow) · [日本語](JA-Session-Workflow) · [한국어](KO-Session-Workflow)

# Working with a Manager session

V70.0.2 Rev 11

You can start the selected script in Manager before connecting. Game-world actions require a connection. `UO.Connect()` starts connecting asynchronously with the saved profile settings. Check `UO.Connected()` before acting in the game world.

The game window runs in a separate process. If the window closes or stops responding, the connection and scripts stay in the session. A new window receives the current world and container state. Server dialogs may need to be opened again.

If the connection drops, `UO.SetPauseScriptOnDisconnectStatus(1)` pauses the current run at a controlled point and lets it resume after reconnection. Ending the session in Manager also stops its scripts.

Manager normally stores the profile catalog, settings and script workspaces in `Game Manager` next to the program. The managed graphical client uses the nearby `Data/Client` and `Data/Profiles` folders. Back up your own script files separately.

<!-- MANAGER-WORKFLOW-REV10 -->

## ManagerUO instances and session lifetime

Each open ManagerUO instance has its own SessionHost for the profiles it runs. Instances that use the same data directory see the same saved profile catalog and settings. Connections, game worlds and running scripts belong to the instance that started them. Closing the game window leaves the session running. Stopping a profile ends its session and scripts.

## Group connection and reconnection

Connect entire group includes profiles hidden by the current filter. ManagerUO skips active profiles, connects the remaining profiles and shows a group summary. A failure in one profile leaves the other requests running.

Enable automatic reconnection in each profile that needs it. Configure a delay of 1–3600 seconds. A server can require a longer wait. Temporary connection errors and dropped connections can be retried. Correct account or protocol errors before connecting again. Disconnect cancels a pending attempt.

Connection and script pausing are separate controls. `UO.SetPauseScriptOnDisconnectStatus(1)` pauses the current run at a checkpoint until the connection returns. With pause disabled, offline work can continue. Check `UO.Connected()` before acting in the game world.

[Settings and profiles](EN-Settings-and-Profiles) · [IDE troubleshooting](EN-Troubleshooting)

[Errors](EN-Errors) · [API](EN-Runtime-API-Manual)
