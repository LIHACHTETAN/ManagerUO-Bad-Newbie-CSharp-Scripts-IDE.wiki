[Українська](Manager-Workspace-and-Journals) · [Русский](RU-Manager-Workspace-and-Journals) · [English](EN-Manager-Workspace-and-Journals) · [Deutsch](DE-Manager-Workspace-and-Journals) · [Français](FR-Manager-Workspace-and-Journals) · [Italiano](IT-Manager-Workspace-and-Journals) · [Español](ES-Manager-Workspace-and-Journals) · [繁體中文](ZH-TW-Manager-Workspace-and-Journals) · [日本語](JA-Manager-Workspace-and-Journals) · [한국어](KO-Manager-Workspace-and-Journals)

# Manager: 창, 로그 및 지도

Manager, Full_Client, Client는 선택한 프로필의 활성 게임 세션을 사용합니다. 게임 창을 닫아도 세션은 종료되지 않습니다. 창, 선택한 패널, 필터 및 초안은 Game Manager에 저장됩니다. 초안을 복원해도 자동 전송하지 않습니다.

게임 채팅은 서버 메시지, 일반 발언, 외침, 파티, 길드 및 동맹을 종류별 체크박스와 함께 표시합니다. 스크립트 로그는 출력, 디버깅 및 실행 오류를 모으며 UO.Print, UO.AddToSystemJournal, UO.AddToSystemJournalEx도 표시합니다. 편집 중 미완성 코드의 진단은 IDE Problems에 남습니다.

로그마다 유지할 최근 줄 수를 지정하세요. 예는 50이나 100입니다. 새 줄이 가장 오래된 줄을 대체합니다. 0은 추가 정리를 끄며 보호용 상한은 캐릭터당 2000줄입니다. 모든 캐릭터 보기에서도 최근 N줄을 표시하지만 각 기록은 따로 보관됩니다. 재시작 후에도 설정이 유지되며 게임 일지 삭제 명령은 전송하지 않습니다.

Manager 지도는 캐릭터별 마지막 사망 위치만 표시합니다. 다음 사망이 이전 위치를 대체합니다. 프로필이나 레이어를 바꾸거나 다시 시작해도 오래된 마커는 복원되지 않습니다.

```csharp
UO.Print("Script started");
UO.AddToSystemJournal("Script journal message");
```

[Home](KO-Home) · [C#](KO-CSharp-Language-Manual) · [UO API](KO-UO-API-by-Topic)

<a name="manager-bad-newbie-defaults"></a>
## Bad Newbie 패널: 독립 설정

Bad Newbie 패널은 Manager 사이드바와 작업 영역에서 열고 별도 창으로 분리할 수 있습니다. 선택한 프로필에는 ViewRange, AutoCloseDoors, IgnoreStaminaCheck를 포함한 22개 독립 설정이 있습니다. 오프라인이나 모듈 비활성 상태에서도 편집하고 저장할 수 있습니다.

이는 이후 실행을 위한 엔진 기본값이며 클라이언트의 GUI Profile과 별개입니다. 실행 중인 스크립트는 자기 값을 유지합니다. 상태는 즉시 적용 가능한지 다음 실행을 위해 저장되는지 표시합니다. 리비전과 창 간 갱신으로 오래된 창이 새 데이터나 다른 프로필 데이터를 덮어쓰지 못합니다.

이동 가능한 파일은 `Game Manager/Bad Newbie/<profileGuidN>.json`입니다. 시작할 때 저장 파일이 있을 때만 기본값을 바꾸며, 없으면 엔진 자체 기본값을 유지합니다. [실행 설정](KO-Script-Gameplay-Settings)을 참조하세요。

[게임 세션과 재연결](KO-Sessions-and-Reconnect)
