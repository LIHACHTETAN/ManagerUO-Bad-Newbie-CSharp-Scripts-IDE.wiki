[Українська](Information-and-Shared-Globals) · [Русский](RU-Information-and-Shared-Globals) · [English](EN-Information-and-Shared-Globals) · [Deutsch](DE-Information-and-Shared-Globals) · [Français](FR-Information-and-Shared-Globals) · [Italiano](IT-Information-and-Shared-Globals) · [Español](ES-Information-and-Shared-Globals) · [繁體中文](ZH-TW-Information-and-Shared-Globals) · [日本語](JA-Information-and-Shared-Globals) · [한국어](KO-Information-and-Shared-Globals)

# Info / Hide / Mount / Global

호출 위치가 표시 방식을 결정합니다. 게임의 그래픽 채팅 명령은 필드, 값, Ctrl+C와 스크롤이 있는 표를 엽니다. 일반 C# 스크립트는 게임 창이 열려 있어도 창이나 타깃 없이 보고서 문자열만 받습니다. 클라이언트가 알고 있는 데이터만 사용할 수 있습니다.

그래픽 채팅에서 인수 없는 Info와 InfoTile은 타깃을 시작합니다. 스크립트의 Info()는 마지막 물체 타깃 또는 플레이어를, InfoTile()은 발밑 지형을 읽습니다. serial, type, 좌표로 대상을 지정합니다. InfoTile(x,y,map)의 세 번째 인수는 맵 번호입니다.

Hide는 로드된 물체를 로컬에서 숨기며 Hiding 기술을 사용하지 않습니다. Resend/Resync는 이 숨김을 해제하고 이전 그리기 상태를 복원합니다. Hide를 반복한 경우도 같습니다. 물체 데이터와 서버 Hidden 플래그는 바뀌지 않습니다.

Mount와 Dismount는 수동 더블 클릭이나 전투 모드 공격 처리를 거치지 않고 개체 사용 요청을 전송합니다. int는 Mount 레이어의 현재 아이템 serial이며 성공 여부가 아닙니다. 서버 응답은 비동기이므로 Mount가 아직 0, Dismount가 제거 전 serial을 반환할 수 있습니다. 응답 후 ObjAtLayer("Mount")를 확인하세요.

`UO.SetGlobal`과 `UO.GetGlobal`은 같은 포터블 설치의 모든 스크립트와 프로필에서 하나의 이름 공간을 공유합니다. 온라인 Manager/Full Client/Client 세션과 오프라인 IDE도 같은 저장소를 사용합니다. C# 지역 변수, 필드와 상수는 각 범위와 실행에 속하며 자동으로 공유 키가 되지 않습니다. 저장 값은 문자열이며 없는 키는 `"N/A"`를 반환합니다. 키는 대소문자를 구분하고 `region` 형식은 `region/name` 쌍을 사용합니다. 공통 파일 `Manager/Game Manager/CSharp/globals.json`을 프로세스 간 잠금으로 새로 읽고 재시작 후에도 보존합니다. Shared 형식도 명시적으로 같은 저장소를 가리킵니다. `Globals` 보기는 스크립트 시작과 관계없이 공유 값을 새로 고치며 오프라인 IDE에서도 동일합니다.

이 완전한 `shared-status.csx` 예제는 공유 키를 쓰고 다시 읽습니다. `status` 변수는 이 C# 코드에 속하고 `manual.example.status` 키는 다른 스크립트와 프로필에서도 사용할 수 있습니다.

~~~csharp
string status = "ready";
UO.SetGlobal("manual.example.status", status);
UO.Print(UO.GetGlobal("manual.example.status"));
~~~

접두사는 C# Scripts IDE에서 설정하며 #은 예시입니다. 인수는 공백으로 구분하고 따옴표 안의 텍스트는 하나의 인수입니다. id는 serial, type은 graphic입니다. xy x y [z]는 해당 위치의 첫 로드 개체, type만 쓰면 첫 일치 개체를 선택합니다. InfoTile(x,y,map)의 세 번째 인수는 Z가 아니라 지도입니다.

InfoGump()는 최신 서버 대화상자 또는 클라이언트 창을 읽습니다. ID나 인덱스로 선택하며 last, LastGump, Last Gump는 최신 창입니다. InfoGumps는 검사 창을 제외한 목록을 반환합니다. 그래픽 명령만 표를 엽니다.

- [UO.Info](KO-API-UO-Info)
- [UO.InfoTile](KO-API-UO-InfoTile)
- [UO.InfoGump](KO-API-UO-InfoGump)
- [UO.InfoGumps](KO-API-UO-InfoGumps)
- [UO.InfoColor](KO-API-UO-InfoColor)
- [UO.InfoFindList](KO-API-UO-InfoFindList)
- [UO.Hide](KO-API-UO-Hide)
- [UO.Mount](KO-API-UO-Mount)
- [UO.Dismount](KO-API-UO-Dismount)
- [UO.SetGlobal](KO-API-UO-SetGlobal)
- [UO.GetGlobal](KO-API-UO-GetGlobal)
- [UO.SetGlobalShared](KO-API-UO-SetGlobalShared)
- [UO.GetGlobalShared](KO-API-UO-GetGlobalShared)
