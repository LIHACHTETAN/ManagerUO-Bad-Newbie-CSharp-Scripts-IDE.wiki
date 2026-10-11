[Українська](Runtime-API-30-Targeting) · [Русский](RU-Runtime-API-30-Targeting) · [English](EN-Runtime-API-30-Targeting) · [Deutsch](DE-Runtime-API-30-Targeting) · [Français](FR-Runtime-API-30-Targeting) · [Italiano](IT-Runtime-API-30-Targeting) · [Español](ES-Runtime-API-30-Targeting) · [繁體中文](ZH-TW-Runtime-API-30-Targeting) · [日本語](JA-Runtime-API-30-Targeting) · [한국어](KO-Runtime-API-30-Targeting)

# 런타임 API — 대상 및 전체

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

각 팀은 C# 서명, 매개변수 및 몇 가지 독립적인 예시가 포함된 카드를 엽니다.

<a id="api-uo-canceltarget"></a>
### [UO.CancelTarget](KO-UO-Topic-targeting#uo-canceltarget)

[Targeting](KO-UO-Topic-targeting)

현재 대상 커서가 활성화된 경우 이를 재정의합니다.

<a id="api-uo-cancelwaittarget"></a>
### [UO.CancelWaitTarget](KO-UO-Topic-targeting#uo-cancelwaittarget)

[Targeting](KO-UO-Topic-targeting)

현재 대상 트랩을 취소합니다(WaitTargetObject, WaitTargetXYZ, WaitTargetTile 등을 통해 설정).

<a id="api-uo-clientrequestobjecttarget"></a>
### [UO.ClientRequestObjectTarget](KO-UO-Topic-targeting#uo-clientrequestobjecttarget)

[Targeting](KO-UO-Topic-targeting)

사용자의 로컬 아이템/캐릭터 선택 십자선을 엽니다. 이전 응답을 재설정합니다. 이는 서버 십자선 예상이나 자동 대상이 아닙니다. ClientTargetResponsePresent/WaitForClientTargetResponse 이후 ClientTargetResponse를 통해 결과를 읽어옵니다. 토지의 선택은 대상으로 간주되지 않습니다. 이전 요청의 오래된 콜백은 무시됩니다.

<a id="api-uo-clientrequesttiletarget"></a>
### [UO.ClientRequestTileTarget](KO-UO-Topic-targeting#uo-clientrequesttiletarget)

[Targeting](KO-UO-Topic-targeting)

타일과 개체를 선택할 수 있는 사용자의 로컬 시야를 엽니다. 답변은 ClientTargetResponse를 통해 이루어집니다. 새 요청은 이전 응답을 재설정합니다.

<a id="api-uo-clienttargetresponse"></a>
### [UO.ClientTargetResponse](KO-UO-Topic-targeting#uo-clienttargetresponse)

[Targeting](KO-UO-Topic-targeting)

배열 [serial, graphic, x, y, z]의 복사본을 반환합니다. 지상/정적의 경우 serial는 0와 같습니다. 대답하기 전에 취소되거나 부적절한 선택이 있는 경우 배열은 비어 있습니다. 먼저 길이를 확인하세요. 선택이 완료되었다고 해서 5개 요소가 보장되는 것은 아닙니다.

<a id="api-uo-clienttargetresponsepresent"></a>
### [UO.ClientTargetResponsePresent](KO-UO-Topic-targeting#uo-clienttargetresponsepresent)

[Targeting](KO-UO-Topic-targeting)

마지막 사용자 선택의 콜백이 이미 완료되면 1를 반환하고, 그렇지 않으면 0를 반환합니다. 완료는 취소를 의미할 수 있습니다. ClientTargetResponse()의 길이를 별도로 확인하세요.

<a id="api-uo-iswaittargetactive"></a>
### [UO.IsWaitTargetActive](KO-UO-Topic-targeting#uo-iswaittargetactive)

[Targeting](KO-UO-Topic-targeting)

대상의 트랩이 현재 무장되어 있으면 true를 반환합니다. 즉, 이전 호출 WaitTargetObject, WaitTargetSelf, WaitTargetLast, WaitTargetTile, WaitTargetXYZ, WaitTargetType 또는 WaitTargetGround가 아직 작동하지 않은 대상에 대한 응답을 대기열에 추가한 경우입니다.

<a id="api-uo-target"></a>
### [UO.Target](KO-UO-Topic-targeting#uo-target)

[Targeting](KO-UO-Topic-targeting)

다양한 오버로드는 다양한 작업을 수행합니다. Target()는 현재/준비된 대상을 취소합니다. Target(object)는 WaitTargetObject와 같은 개체를 대기열에 넣습니다. Target(targetKey,target)은 명시적인 대상 ID와 함께 프로토콜 응답을 보냅니다. 대상은 serial, 명명된 개체 또는 'lasttile' 문자열일 수 있습니다. 7개의 인수는 targetKey, object, targetType, graphic/type, x,y,z를 지정합니다. targetType=0 — 개체, 1 — 셀. 일반 스크립트의 경우 WaitTargetObject/WaitTargetTile가 선호됩니다. 낮은 수준 양식의 경우 targetKey는 서버 요청과 일치해야 합니다.

<a id="api-uo-targetbyresource"></a>
### [UO.TargetByResource](KO-UO-Topic-targeting#uo-targetbyresource)

[Targeting](KO-UO-Topic-targeting)

리소스 유형으로 지정된 개체를 대상으로 "리소스별 대상" 패킷을 서버로 보냅니다.

<a id="api-uo-targetid"></a>
### [UO.TargetID](KO-UO-Topic-targeting#uo-targetid)

[Targeting](KO-UO-Topic-targeting)

현재 대상 커서의 ID를 반환합니다.

<a id="api-uo-targeting"></a>
### [UO.Targeting](KO-UO-Topic-targeting#uo-targeting)

[Targeting](KO-UO-Topic-targeting)

서버/클라이언트 타겟팅 엔진 TargetManager가 현재 활성화되어 있으면 1를 반환하고, 그렇지 않으면 0를 반환합니다. 검사에서는 대상을 선택하거나 응답을 대기열에 넣지 않습니다.

<a id="api-uo-targetpresent"></a>
### [UO.TargetPresent](KO-UO-Topic-targeting#uo-targetpresent)

[Targeting](KO-UO-Topic-targeting)

서버/클라이언트 타겟팅 엔진 TargetManager가 현재 활성화되어 있으면 1를 반환하고, 그렇지 않으면 0를 반환합니다. 검사에서는 대상을 선택하거나 응답을 대기열에 넣지 않습니다.

<a id="api-uo-targettoobject"></a>
### [UO.TargetToObject](KO-UO-Topic-targeting#uo-targettoobject)

[Targeting](KO-UO-Topic-targeting)

이 빌드에서는 WaitTargetObject를 호출하고 serial를 응답 대기열에 넣습니다. 따라서 팀은 서버 시야가 나타나기 전에도 응답을 준비할 수 있습니다. 반환 값이 없습니다. 응답을 보내더라도 서버 작업의 성공이 보장되지는 않습니다.

<a id="api-uo-targettotile"></a>
### [UO.TargetToTile](KO-UO-Topic-targeting#uo-targettotile)

[Targeting](KO-UO-Topic-targeting)

WaitTargetTile를 통해 응답 type,x,y,z를 서버 대상의 대기열에 넣습니다. TargetToTile이라는 이름이 반드시 즉각적인 응답을 의미하는 것은 아닙니다. 아직 시각이 없으면 응답은 준비된 상태로 유지됩니다.

<a id="api-uo-targettoxyz"></a>
### [UO.TargetToXYZ](KO-UO-Topic-targeting#uo-targettoxyz)

[Targeting](KO-UO-Topic-targeting)

graphic/type=0를 사용하여 서버 시야에 대한 응답 대기열의 x,y,z 좌표를 배치합니다. 화면 픽셀이 아닌 게임 맵 좌표가 사용됩니다.

<a id="api-uo-tickstarget"></a>
### [UO.TicksTarget](KO-UO-Topic-targeting#uo-tickstarget)

[Targeting](KO-UO-Topic-targeting)

해당 명령어에서 타겟이 준비되었을 때 저장된 UO.Timer 값을 반환합니다. 단위는 1/10초입니다. ID 광경이 아닙니다.

<a id="api-uo-waitforclienttargetresponse"></a>
### [UO.WaitForClientTargetResponse](KO-UO-Topic-targeting#uo-waitforclienttargetresponse)

[Targeting](KO-UO-Topic-targeting)

사용자가 마지막 로컬 선택을 완료할 때까지 기다립니다. 1 - 콜백 수신, 0 - 시간 초과. 밀리초 단위의 매개변수, 폴링 단계는 25 ms 이하입니다. 취소하면 요청도 종료되므로 ClientTargetResponse() 배열을 확인하세요.

<a id="api-uo-waitfortarget"></a>
### [UO.WaitForTarget](KO-UO-Topic-targeting#uo-waitfortarget)

[Targeting](KO-UO-Topic-targeting)

서버 십자선이 나타날 때까지 지정된 시간(밀리초)만 기다립니다. 범위가 존재하는 경우 1를 반환하고 시간이 만료된 경우 0를 반환합니다. 0 또는 음의 시간 초과는 오래 기다리지 않고 확인하는 것을 의미합니다. 이 빌드의 폴링 기간은 25ms를 넘지 않습니다. 100 ms에 관한 이전 핸드북의 설명은 여기에 적용되지 않습니다. 개체를 선택하거나 자동 대상을 설정하지 않습니다. 일반 TargetManager가 확인됩니다. 활성 로컬 선택 커서도 결과에 영향을 미칠 수 있습니다. 서버 요청을 기다리는 방법으로 ClientRequestObjectTarget을 사용하지 마세요.

<a id="api-uo-waittarget"></a>
### [UO.WaitTarget](KO-UO-Topic-targeting#uo-waittarget)

[Targeting](KO-UO-Topic-targeting)

컴팩트한 자동 타겟 선택. 특정 serial/이름이 지정된 개체가 직접 대기열에 추가됩니다. 0 및 -1 값을 사용하면 type, 색상, 거리, 악명, 가장 가까운 필터 및 maxZ 필터를 사용하여 로드된 캐릭터/아이템으로 검색할 수 있습니다. Ignore가 고려됩니다. 일치하는 항목이 없으면 준비된 대상이 삭제됩니다. 팀은 아이템을 캐스팅하거나 사용하기 시작하지 않습니다.

<a id="api-uo-waittargetground"></a>
### [UO.WaitTargetGround](KO-UO-Topic-targeting#uo-waittargetground)

[Targeting](KO-UO-Topic-targeting)

그래픽과 선택적 색상을 기준으로 지상에 로드된 아이템을 검색한 다음 해당 아이템을 대상 대기열에 serial 배치합니다. 이는 정적 지도 타일이 아닌 항목에 대한 검색입니다. 결과가 없으면 다음 자동 응답을 취소합니다.

<a id="api-uo-waittargetlast"></a>
### [UO.WaitTargetLast](KO-UO-Topic-targeting#uo-waittargetlast)

[Targeting](KO-UO-Topic-targeting)

서버 대상에 대한 응답 대기열에 lasttarget를 배치합니다. 마지막 대상이 여전히 유효한지 확인하세요.

<a id="api-uo-waittargetobject"></a>
### [UO.WaitTargetObject](KO-UO-Topic-targeting#uo-waittargetobject)

[Targeting](KO-UO-Topic-targeting)

서버 대상에 대한 응답 대기열에 serial를 배치합니다. 이미 시력을 사용할 수 있는 경우 관리자는 즉시 응답할 수 있습니다. 그렇지 않으면 목표는 다음 광경을 기다립니다. 두 개의 인수는 두 개체의 시퀀스를 지정합니다. 이 명령은 동작 자체(시전, 도구 또는 스킬 사용)를 실행하지 않습니다. 문자열 형식은 self 및 lasttarget와 같은 명명된 개체를 확인합니다.

<a id="api-uo-waittargetobjecttype"></a>
### [UO.WaitTargetObjectType](KO-UO-Topic-targeting#uo-waittargetobjecttype)

[Targeting](KO-UO-Topic-targeting)

명시적으로 지정된 개체 ID와 지상에서 발견된 그래픽 항목 type/color라는 두 가지 대상의 시퀀스를 준비합니다. 개체 중 하나가 발견되지 않으면 다음 자동 대상이 취소됩니다.

<a id="api-uo-waittargetself"></a>
### [UO.WaitTargetSelf](KO-UO-Topic-targeting#uo-waittargetself)

[Targeting](KO-UO-Topic-targeting)

서버 십자선에 대한 응답 대기열에 현재 문자를 배치합니다. WaitTargetObject("self")과 동일합니다.

<a id="api-uo-waittargettile"></a>
### [UO.WaitTargetTile](KO-UO-Topic-targeting#uo-waittargettile)

[Targeting](KO-UO-Topic-targeting)

서버 대상에 대한 응답 큐에 타일 좌표를 배치합니다. 단일 인수 형식은 'lasttile' 문자열만 허용합니다. 마지막 타일이 누락되면 다음 자동 응답이 취소됩니다. x,y,z 형식은 graphic/type=0;를 사용합니다. type,x,y,z 형식을 사용하면 그래픽을 지정할 수 있습니다. 유효한 지도 좌표와 고도를 사용하세요. 이것은 마우스 지형 선택 명령이 아닙니다.

<a id="api-uo-waittargettype"></a>
### [UO.WaitTargetType](KO-UO-Topic-targeting#uo-waittargettype)

[Targeting](KO-UO-Topic-targeting)

하위 컨테이너의 로드된 콘텐츠를 포함하여 배낭에서 해당 그래픽의 항목을 검색하고 찾은 serial를 대상 대기열에 배치합니다. 생략된 색상은 -1(모든 색상)입니다. 항목이 누락된 경우 이를 보고하고 다음 자동 응답을 취소합니다.
