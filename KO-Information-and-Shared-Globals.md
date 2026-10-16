[Українська](Information-and-Shared-Globals) · [Русский](RU-Information-and-Shared-Globals) · [English](EN-Information-and-Shared-Globals) · [Deutsch](DE-Information-and-Shared-Globals) · [Français](FR-Information-and-Shared-Globals) · [Italiano](IT-Information-and-Shared-Globals) · [Español](ES-Information-and-Shared-Globals) · [繁體中文](ZH-TW-Information-and-Shared-Globals) · [日本語](JA-Information-and-Shared-Globals) · [한국어](KO-Information-and-Shared-Globals)

# Info / Hide / Mount / Global

Info 쿼리는 데이터를 스크립트에 반환하며 게임 창이 열려 있으면 필드 이름과 값을 분리한 표도 엽니다. 구분선, 선택, Ctrl+C와 스크롤을 지원합니다. 그래픽 창이 없으면 GUI를 만들지 않습니다. 클라이언트가 아는 정보만 제공하며 서버의 비공개 상태는 조회할 수 없습니다.

Info는 아이템이나 캐릭터, InfoTile은 지형과 정적 개체, InfoGump는 지정 서버 창, InfoGumps는 활성 서버 창 목록을 조사합니다. Info와 InfoTile에 인수가 없으면 그래픽 대상 커서를 요청합니다. 창이 없으면 serial 또는 좌표를 지정하세요. 인수 없는 반환 문자열은 대상 선택 안내입니다.

Hide는 로드된 개체를 현재 클라이언트에서만 숨기며 Hiding 기술을 사용하지 않습니다. 플레이어 자신은 숨길 수 없습니다. 인수가 없으면 대상 선택, serial은 직접 숨김, type과 좌표는 일치 개체 선택입니다.

Mount와 Dismount는 수동 더블 클릭이나 전투 모드 공격 처리를 거치지 않고 개체 사용 요청을 전송합니다. int는 Mount 레이어의 현재 아이템 serial이며 성공 여부가 아닙니다. 서버 응답은 비동기이므로 Mount가 아직 0, Dismount가 제거 전 serial을 반환할 수 있습니다. 응답 후 ObjAtLayer("Mount")를 확인하세요.

SetGlobal과 GetGlobal은 모든 스크립트, 프로필과 Full Client/Client 프로세스에서 공유합니다. 값은 문자열이고 없는 키는 "N/A"입니다. 키는 대소문자를 구분하며 region 형식은 region/name 쌍입니다. Manager/Game Manager/CSharp/globals.json을 프로세스 간 잠금으로 새로 읽고 재시작 후에도 보존합니다. Shared 형식도 같은 저장소입니다.

접두사는 C# Scripts IDE에서 설정하며 #은 예시입니다. 인수는 공백으로 구분하고 따옴표 안의 텍스트는 하나의 인수입니다. id는 serial, type은 graphic입니다. xy x y [z]는 해당 위치의 첫 로드 개체, type만 쓰면 첫 일치 개체를 선택합니다. InfoTile(x,y,map)의 세 번째 인수는 Z가 아니라 지도입니다.

InfoGump()와 InfoGump last / Info Gump Last Gump는 마지막 활성 서버 창을 읽습니다. 명시적 ID로 특정 창을 선택할 수 있습니다. 정보 창은 마지막 서버 gump를 대체하지 않습니다. InfoGumps는 목록을 반환하고 그래픽 창이 있으면 표로 표시합니다.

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
