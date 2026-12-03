# UO 명령을 쓰는 경우

[Коли використовувати команди UO](API-When-to-Use) · [When to use UO commands](EN-API-When-to-Use) · [Когда использовать команды UO](RU-API-When-to-Use) · [Wann UO-Befehle sinnvoll sind](DE-API-When-to-Use) · [Quand utiliser les commandes UO](FR-API-When-to-Use) · [Quando usare i comandi UO](IT-API-When-to-Use) · [Cuándo usar los comandos UO](ES-API-When-to-Use) · [何時使用 UO 命令](ZH-TW-API-When-to-Use) · [UO コマンドの使いどころ](JA-API-When-to-Use) · [UO 명령을 쓰는 경우](KO-API-When-to-Use)

[A–Z](KO-Runtime-API-Alphabetical-Index)

## 캐릭터와 아이템

| 명령 | 사용할 때 |
| --- | --- |
| [UO.GetHP](KO-UO-Topic-character-Part-2#uo-gethp) · [UO.GetMaxHP](KO-UO-Topic-character-Part-2#uo-getmaxhp) | 치료하거나 후퇴하기 전에 현재와 최대 체력을 원하는 기준과 비교합니다. |
| [UO.FindType](KO-UO-Topic-search-Part-2#uo-findtype) · [UO.GetFoundItems](KO-UO-Topic-search-Part-2#uo-getfounditems) | 알고 있는 아이템 유형은 FindType으로 검색합니다. 같은 검색의 모든 결과가 필요하면 즉시 GetFoundItems를 호출합니다. |
| [UO.GetWorldItems](KO-UO-Topic-search-Part-2#uo-getworlditems) | 불러온 아이템의 필터링된 목록이 필요하면 GetWorldItems를 한 번 호출하고 결과를 사용합니다. |

## 이동과 타기팅

| 명령 | 사용할 때 |
| --- | --- |
| [UO.MoveXY](KO-UO-Topic-movement#uo-movexy) · [UO.MoveXYZ](KO-UO-Topic-movement#uo-movexyz) | 지정된 X/Y 좌표로 이동하려면 MoveXY를 씁니다. 층이나 높이가 중요하면 MoveXYZ를 씁니다. |
| [UO.GetPathArray3D](KO-UO-Topic-movement#uo-getpatharray3d) | 걸음 수를 비교하거나 목적지 도달 여부를 확인하려면 캐릭터를 움직이기 전에 경로를 계산합니다. |
| [UO.Follow](KO-UO-Topic-movement#uo-follow) · [UO.FollowState](KO-API-UO-FollowState) · [UO.MoverStop](KO-UO-Topic-movement#uo-moverstop) | 이동 중 다른 코드도 실행하려면 Follow를 씁니다. FollowState로 상태를 보고 MoverStop으로 멈춥니다. 도착 좌표는 따로 확인합니다. |
| [UO.moveHiddenObstacleRadius](KO-API-UO-moveHiddenObstacleRadius) | 서버가 거부한 걸음을 우회할 공간이 더 필요하다면 이동 전에 반경을 설정합니다. 일반 벽과 문에는 기존 경로 탐색 규칙이 적용됩니다. |
| [UO.WaitTargetObject](KO-UO-Topic-targeting#uo-waittargetobject) · [UO.CancelTarget](KO-UO-Topic-targeting#uo-canceltarget) | 다음 작업의 대상으로 이미 알고 있는 물체를 준비하려면 WaitTargetObject를 씁니다. 작업을 끝내거나 중단한 뒤 남은 커서는 CancelTarget으로 해제합니다. |

## 메시지, 창 및 세션

| 명령 | 사용할 때 |
| --- | --- |
| [UO.Print](KO-UO-Topic-client-ui#uo-print) · [UO.CharPrint](KO-UO-Topic-client-ui#uo-charprint) · [UO.UOSay](KO-UO-Topic-speech-chat#uo-uosay) | 스크립트 상태를 게임 창 왼쪽 아래와 저널에 표시하려면 `Print`를 사용하세요. 보이는 대상 위에 텍스트를 띄우려면 `CharPrint`를 사용하세요. `UOSay`는 말을 게임 서버로 전송합니다. |
| [UO.WaitJournalLine](KO-UO-Topic-journal-Part-2#uo-waitjournalline) · [UO.WaitJournalLineSystem](KO-UO-Topic-journal-Part-2#uo-waitjournallinesystem) | 동작이 저널에 한 줄을 남긴다면 실행 전에 시작 시각을 기록하고 `WaitJournalLine`을 사용하세요. 시스템 줄만 찾으려면 `WaitJournalLineSystem`을 선택하세요. 밀리초 단위 양수는 대기 시간을 제한하고 0은 무기한 기다립니다. |
| [UO.Info](KO-UO-Topic-diagnostics-introspection#uo-info) · [UO.InfoColor](KO-UO-Topic-diagnostics-introspection#uo-infocolor) · [UO.InfoTile](KO-UO-Topic-diagnostics-introspection#uo-infotile) | 대상 정보는 `Info`, 색조는 `InfoColor`, 지도 타일 정보는 `InfoTile`로 확인하세요. 그래픽 클라이언트에서 인수 없이 호출하면 대상을 선택할 수 있습니다. 스크립트에서는 이미 아는 일련번호나 좌표를 넘기고 반환된 텍스트를 사용하세요. |
| [UO.WaitForTarget](KO-UO-Topic-targeting#uo-waitfortarget) · [UO.CancelTarget](KO-UO-Topic-targeting#uo-canceltarget) · [UO.CancelWaitTarget](KO-UO-Topic-targeting#uo-cancelwaittarget) | 대상 커서를 요청하는 동작을 실행한 뒤 밀리초 단위 제한을 지정해 `WaitForTarget`을 호출하세요. 대상을 선택하기 전에 결과를 확인하세요. 커서가 남으면 `CancelTarget`으로 커서를 닫고 대기열을 비우세요. `CancelWaitTarget`은 대기열만 비웁니다. |
| [UO.WaitMenu](KO-UO-Topic-menus-context-menus#uo-waitmenu) · [UO.CancelMenu](KO-UO-Topic-menus-context-menus#uo-cancelmenu) | 기존 메뉴에서 항목을 선택하려면 메뉴가 열리기 전에 `WaitMenu`로 제목과 선택지 문구를 등록해 자동 응답을 준비하세요. 더 이상 필요하지 않으면 `CancelMenu`로 대기 중인 메뉴 동작을 제거하세요. |
| [UO.GetGumpsCount](KO-UO-Topic-gumps#uo-getgumpscount) · [UO.GetGumpInfo](KO-UO-Topic-gumps#uo-getgumpinfo) · [UO.NumGumpButton](KO-UO-Topic-gumps#uo-numgumpbutton) | 검프가 열리면 `GetGumpsCount`로 창 개수를 확인하고 `GetGumpInfo`로 필요한 창을 찾으세요. 현재 인덱스와 버튼 ID를 `NumGumpButton`에 전달하세요. 열린 창 목록이 달라지면 인덱스를 다시 찾으세요. |
| [UO.Connect](KO-UO-Topic-client-connection#uo-connect) · [UO.Connected](KO-UO-Topic-client-connection#uo-connected) · [UO.Disconnect](KO-UO-Topic-client-connection#uo-disconnect) | 수동 로그인을 요청하려면 `Connect`를 호출하세요. 요청 후에 로그인이 진행되므로 게임 세계에서 동작하기 전에 `Connected`를 확인하세요. `Disconnect`는 게임 연결을 끊으며, 자동 재연결이 켜져 있으면 다시 연결될 수 있습니다. |
| [UO.SetARStatus](KO-UO-Topic-character-Part-4#uo-setarstatus) · [UO.SetPauseScriptOnDisconnectStatus](KO-UO-Topic-scripts-runtime#uo-setpausescriptondisconnectstatus) | 자동 재연결을 허용하려면 `SetARStatus(1)`을 사용하세요. 연결이 끊긴 동안 스크립트를 일시 중지하려면 `SetPauseScriptOnDisconnectStatus(1)`도 설정하세요. 재연결과 일시 중지는 별도 설정입니다. |
| [UO.StartScript](KO-UO-Topic-scripts-runtime#uo-startscript) · [UO.GetScriptsList](KO-UO-Topic-scripts-runtime#uo-getscriptslist) · [UO.GetScriptState](KO-UO-Topic-scripts-runtime#uo-getscriptstate) | 저장된 파일을 경로로 실행하려면 `StartScript`를 사용하세요. `0xFFFF`는 실행 실패를 뜻합니다. 성공하면 스크립트 개수가 반환되므로 `GetScriptState`에 넘길 현재 인덱스는 `GetScriptsList`로 구하세요. |
| [UO.SetGlobalShared](KO-API-UO-SetGlobalShared) · [UO.GetGlobalShared](KO-API-UO-GetGlobalShared) | 같은 저장소를 사용하는 프로필끼리 간단한 상태를 공유하려면 `SetGlobalShared`로 쓰고 `GetGlobalShared`로 읽으세요. 키가 없으면 `N/A`를 반환합니다. 같은 파일을 반복해서 쓰지 않도록 값이 바뀌었을 때만 저장하세요. |
