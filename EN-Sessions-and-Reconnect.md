[Українська](Sessions-and-Reconnect) · [Русский](RU-Sessions-and-Reconnect) · [English](EN-Sessions-and-Reconnect) · [Deutsch](DE-Sessions-and-Reconnect) · [Français](FR-Sessions-and-Reconnect) · [Italiano](IT-Sessions-and-Reconnect) · [Español](ES-Sessions-and-Reconnect) · [繁體中文](ZH-TW-Sessions-and-Reconnect) · [日本語](JA-Sessions-and-Reconnect) · [한국어](KO-Sessions-and-Reconnect)

# Game sessions and reconnection

What changed in V65.0.3.

## Play offline

Select a profile with C# enabled and load the file in its Scripts list. Select **Play** on the file row. The initial code can run in an offline session. For operations that require a live world, select **Connect** in Manager or call `UO.Connect()` from the script. Connection is asynchronous. Check `UO.Connected()` before game actions.

## Game window

**Open game client** displays the connected character’s current world in a separate graphics process. Closing the window or a failure in that process leaves the connection and scripts in the session. Reopening builds the view from the current world without retaining a replay log. You may need to reopen individual server dialogs.

## Connection loss

If automatic reconnect is enabled, the profile’s delay applies. The existing script run remains active. A script that enables `UO.SetPauseScriptOnDisconnectStatus(1)` waits for the connection to return and then resumes. Disconnecting from the server manually leaves the session offline and suppresses retries. **End session** stops the session and its scripts.

## Choose or create a character

For manual entry, select the character in Manager. When the server offers character creation, **Create character** shows the available choices. Manager waits for server confirmation.

## Error numbers

Look up a numbered message in the error reference. The diagnostic ID identifies the specific event in the local report.

## Where data is stored

Manager normally stores the profile catalog, settings and script workspaces in `Game Manager` next to the program. The managed graphical client uses the nearby `Data/Client` and `Data/Profiles` folders. Back up your own script files separately.

[Error numbers and troubleshooting](EN-Errors)
