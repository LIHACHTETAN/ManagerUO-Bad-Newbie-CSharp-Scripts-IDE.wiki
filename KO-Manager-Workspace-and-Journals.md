[Українська](Manager-Workspace-and-Journals) · [Русский](RU-Manager-Workspace-and-Journals) · [English](EN-Manager-Workspace-and-Journals) · [Deutsch](DE-Manager-Workspace-and-Journals) · [Français](FR-Manager-Workspace-and-Journals) · [Italiano](IT-Manager-Workspace-and-Journals) · [Español](ES-Manager-Workspace-and-Journals) · [繁體中文](ZH-TW-Manager-Workspace-and-Journals) · [日本語](JA-Manager-Workspace-and-Journals) · [한국어](KO-Manager-Workspace-and-Journals)

# Manager: 창, 로그 및 지도

Manager, Full_Client, Client는 게임 세션을 공유합니다. 게임 창을 닫아도 세션은 종료되지 않습니다. 창, 선택한 패널, 필터 및 초안은 Game Manager에 저장됩니다. 초안을 복원해도 자동 전송하지 않습니다.

게임 채팅은 서버 메시지, 일반 발언, 외침, 파티, 길드 및 동맹을 종류별 체크박스와 함께 표시합니다. 스크립트 로그는 출력, 디버깅 및 실행 오류를 모으며 UO.Print, UO.AddToSystemJournal, UO.AddToSystemJournalEx도 표시합니다. 편집 중 미완성 코드의 진단은 IDE Problems에 남습니다.

로그마다 유지할 최근 줄 수를 지정하세요. 예는 50이나 100입니다. 새 줄이 가장 오래된 줄을 대체합니다. 0은 추가 정리를 끄며 보호용 상한은 캐릭터당 2000줄입니다. 모든 캐릭터 보기에서도 최근 N줄을 표시하지만 각 기록은 따로 보관됩니다. 재시작 후에도 설정이 유지되며 게임 일지 삭제 명령은 전송하지 않습니다.

Manager 지도는 캐릭터별 마지막 사망 위치만 표시합니다. 다음 사망이 이전 위치를 대체합니다. 프로필이나 레이어를 바꾸거나 다시 시작해도 오래된 마커는 복원되지 않습니다.

```csharp
UO.Print("Script started");
UO.AddToSystemJournal("Script journal message");
```

[Home](KO-Home) · [C#](KO-CSharp-Language-Manual) · [UO API](KO-UO-API-by-Topic)
