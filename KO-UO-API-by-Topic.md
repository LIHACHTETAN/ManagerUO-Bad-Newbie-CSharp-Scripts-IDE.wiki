[Українська](UO-API-by-Topic) · [Русский](RU-UO-API-by-Topic) · [English](EN-UO-API-by-Topic) · [Deutsch](DE-UO-API-by-Topic) · [Français](FR-UO-API-by-Topic) · [Italiano](IT-UO-API-by-Topic) · [Español](ES-UO-API-by-Topic) · [繁體中文](ZH-TW-UO-API-by-Topic) · [日本語](JA-UO-API-by-Topic) · [한국어](KO-UO-API-by-Topic)

# 주제별 UO API

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

하려는 작업에 맞는 주제를 고르세요. 각 명령 페이지에서 매개변수, 반환값, 사용 예제를 확인할 수 있습니다.

[엔진 호출과 내부 함수](KO-Runtime-Call-Flow)

[UO 명령을 쓰는 경우](KO-API-When-to-Use)

<!-- UO-TOPIC-NAV -->

- [캐릭터, 장비 및 생물](KO-UO-API-by-Topic#uo-task-character)
- [아이템, 보관함 및 거래](KO-UO-API-by-Topic#uo-task-items)
- [이동, 지도 및 게임 세계](KO-UO-API-by-Topic#uo-task-movement)
- [대상 지정, 전투 및 마법](KO-UO-API-by-Topic#uo-task-targeting)
- [대화와 저널](KO-UO-API-by-Topic#uo-task-journal)
- [클라이언트 화면과 조작](KO-UO-API-by-Topic#uo-task-client-ui)
- [세션, 프로필 및 스크립트](KO-UO-API-by-Topic#uo-task-client-connection)
- [데이터, 연동 및 진단](KO-UO-API-by-Topic#uo-task-http)

<a name="uo-task-character"></a>

## 캐릭터, 장비 및 생물

| 섹션 | 목적지 |
| --- | --- |
| [캐릭터](KO-UO-Topic-character) | 캐릭터의 상태, 특성, 저항 및 장비. 특정 엔터티의 경우 명령 카드에 있으면 serial로 오버로드를 사용하세요. [UO.Equipt](KO-UO-Topic-character#uo-equipt-integer). |
| [캐릭터와 생물](KO-UO-Topic-mobiles) | 클라이언트가 이미 알고 있는 캐릭터, NPC, 몬스터 및 애완동물입니다. Serial은 특정 생물체, body/type 그래픽을 정의합니다. 이것은 다른 의미입니다. [UO.IsNPC](KO-UO-Topic-mobiles#uo-isnpc-explicit). |
| [버프 및 효과](KO-UO-Topic-buffs-effects) | 효과 및 상태 확인 패널. 부정적인 상태 확인이 가능한 모든 효과가 없다는 것을 의미하지는 않습니다. |
| [스킬](KO-UO-Topic-skills) | 스킬 적용, 값 읽기 및 스킬 잠금 관리. 스킬의 이름과 작업의 가용성은 클라이언트/서버에서 지원하는 데이터에 따라 다릅니다. |

<a name="uo-task-items"></a>

## 아이템, 보관함 및 거래

| 섹션 | 목적지 |
| --- | --- |
| [아이템](KO-UO-Topic-items) | 객체의 속성, 사용 및 전송. 시리얼은 특정 항목을 선택합니다. type/graphic 보기를 선택합니다. 스택 단위의 전송과 전송된 항목 수는 서로 다른 매개변수를 갖습니다. |
| [컨테이너](KO-UO-Topic-containers) | 내용을 읽고 대상 컨테이너를 열고 선택합니다. 닫혀 있거나 아직 로드되지 않은 컨테이너는 클라이언트에게 전체 항목 목록을 제공하지 않습니다. |
| [검색](KO-UO-Topic-search) | 검색 영역 및 필터를 선택하고 결과, 발견된 항목 목록 및 예외를 처리합니다. 명령 카드에서 "찾을 수 없음" 값을 확인하세요: serial, 수량 및 목록 - 다른 결과. |
| [상점 및 상인](KO-UO-Topic-shops-vendors) | 구매, 판매, 상점 목록, 지연 및 개인 판매자 가격. AllPrice 및 MassPriceMove는 옵션에 지정된 항목의 type를 사용합니다. |
| [거래](KO-UO-Topic-trade) | 플레이어 간 안전한 교환을 위한 창: 참가자, 컨테이너, 상태, 확인 및 취소. |

<a name="uo-task-movement"></a>

## 이동, 지도 및 게임 세계

| 섹션 | 목적지 |
| --- | --- |
| [이동](KO-UO-Topic-movement) | 캐릭터 이동, 경로 구축, 문, 장애물 및 단계 지연. 물건을 옮기는 명령은 아이템 → Moving 아이템에 있습니다. [UO.LimitMove](KO-API-UO-LimitMove) — 이동 거리 제한. |
| [세계와 기하학](KO-UO-Topic-world-geometry) | 좌표, 거리, 시선, 크로스컨트리 능력 및 지도 데이터. 경로를 얻는 방법은 이동 항목에 별도로 설명되어 있습니다. |
| [다세대 및 주택](KO-UO-Topic-multis-houses) | 세계의 복합 개체: 집과 기타 여러 가지, 지도에서의 해당 부분 및 위치. |
| [보트](KO-UO-Topic-boats) | 보트의 이동 및 정지를 제어합니다. 팀 가용성은 현재 보트와 서버에 따라 결정됩니다. |

<a name="uo-task-targeting"></a>

## 대상 지정, 전투 및 마법

| 섹션 | 목적지 |
| --- | --- |
| [Targeting](KO-UO-Topic-targeting) | 대상 커서 및 사전 설정된 응답을 사용한 수동 응답 WaitTarget. 예상 목표를 설정하는 것과 작업을 수행하는 것은 별개의 작업입니다. |
| [전투](KO-UO-Topic-combat) | 공격, 전투 모드, 무기 능력 및 붕대 치유. 클라이언트의 요청과 서버가 취하는 조치는 다릅니다. |
| [마법](KO-UO-Topic-magic) | 마법을 이용한 주문, 능력 및 움직임. 타겟 액션을 위해서는 타겟을 미리 설정하고 적용 조건을 확인하세요. |


<a name="uo-task-journal"></a>

## 대화와 저널

| 섹션 | 목적지 |
| --- | --- |
| [Journal](KO-UO-Topic-journal) | 메시지, 줄 인덱스, 시간, 색상 및 serial 작성자를 검색하고 기다립니다. 작업 후에 예상되는 메시지와 이전 로그 줄을 분리하세요. |
| [스피치&채팅](KO-UO-Topic-speech-chat) | 캐릭터 음성, 감정, 채팅 채널 및 필터. 클라이언트의 로컬 메시지 인쇄는 클라이언트 UI에 있습니다. |
| [파티](KO-UO-Topic-party) | 그룹 초대, 회원, 종료 및 메시지. 이러한 거래는 일반적인 연설 및 상업적 거래와 다릅니다. |
| [도서](KO-UO-Topic-books) | 게임북 읽기 및 편집: 제목, 페이지 및 텍스트. 유효한 페이지 번호와 녹음 효과는 카드를 참조하세요. |

<a name="uo-task-client-ui"></a>

## 클라이언트 화면과 조작

| 섹션 | 목적지 |
| --- | --- |
| [클라이언트 UI](KO-UO-Topic-client-ui) | 메시지 표시, 서비스 창, 개체 표시 및 IDE 열기. 이 단계는 서버에 음성을 보내는 것을 대체하지 않습니다. |
| [Gump 창](KO-UO-Topic-gumps) | 서버 창 읽기 및 응답 보내기: 버튼, 확인란, 라디오 버튼 및 필드. ID 창, serial 소유자 및 열린 창 색인은 서로 바꿔 사용할 수 없습니다. |
| [메뉴 및 컨텍스트 메뉴](KO-UO-Topic-menus-context-menus) | 이전 메뉴, 상황에 맞는 메뉴 및 텍스트 입력. 이는 별도의 메커니즘입니다. 원하는 메뉴의 답변에서 항목 번호를 가져옵니다. |
| [마우스 및 키보드](KO-UO-Topic-mouse-keyboard) | 마우스 및 키보드 입력. 화면 좌표, 월드 셀, 검프 내부 좌표는 서로 다른 의미를 갖습니다. |
| [Sound 및 시각적 환경](KO-UO-Topic-sound-visual-environment) | 소리, 조명, 계절 및 클라이언트 날씨 효과. |

<a name="uo-task-client-connection"></a>

## 세션, 프로필 및 스크립트

| 섹션 | 목적지 |
| --- | --- |
| [클라이언트 및 연결](KO-UO-Topic-client-connection) | 연결, 월드 입장 상태, 대기 시간, 서버 주소 및 캐릭터 목록입니다. |
| [프록시](KO-UO-Topic-proxy) | 프록시에 대해 호환되는 이름 API. 등록부에 이름이 있다는 것만으로는 운송 지원을 증명할 수 없습니다. 실제 제한사항은 각 카드에 표시되어 있습니다. |
| [프로필 및 구성](KO-UO-Topic-profiles-configuration) | 프로필, 설정 저장, 전역 값 및 단축키. 전역 런타임 값과 로컬 프로시저 변수의 수명은 다릅니다. [UO.GetGlobalShared](KO-API-UO-GetGlobalShared) · [UO.SetGlobalShared](KO-API-UO-SetGlobalShared). |
| [스크립트 및 런타임](KO-UO-Topic-scripts-runtime) | 시작, 일시 중지, 중지 스크립트 및 프로시저, 인스턴스 정보, 이벤트 및 대기. Terminate 및 StopScript는 서로 다른 실행 수준에서 작동합니다. |
| [녹화/재생](KO-UO-Topic-record-playback) | 지원되는 작업을 기록하고 반복하세요. 녹음 및 재생 제한의 구성은 명령 구현에 따라 결정됩니다. |

<a name="uo-task-http"></a>

## 데이터, 연동 및 진단

| 섹션 | 목적지 |
| --- | --- |
| [HTTP](KO-UO-Topic-http) | HTTP-질의 및 응답 읽기. 상태 코드, 헤더, 응답 본문은 별도의 데이터입니다. [UO.Messenger](KO-UO-Topic-http#uo-messenger) - Telegram, Discord 및 Viber의 문자 메시지. |
| [파일/JSON/데이터](KO-UO-Topic-files-json-data) | 파일, JSON, C# 배열 및 컬렉션, 호환되는 UO 도우미. 내장 기능 C#는 UO 없이 작성됩니다. |
| [변환 및 호환성](KO-UO-Topic-conversion-compatibility) | 숫자, serial 및 레거시 스크립트 형식을 변환합니다. 호환 가능한 이름에는 제한 사항이 있거나 명시적으로 금지된 작업이 있을 수 있습니다. 이는 카드에 표시되어 있습니다. |
| [현지화](KO-UO-Topic-localization) | 지역화된 cliloc 텍스트 및 인코딩 정보를 검색합니다. 언어를 변경할 때 명령 이름 API은 번역되지 않습니다. |
| [진단 및 성찰](KO-UO-Topic-diagnostics-introspection) | 물체, 타일 및 검프 검사, 이름, 매개변수 및 서명 확인 API. 서명이 있다고 해서 현재 상태에서 게임 작업의 가능성이 확인되는 것은 아닙니다. [Info / Hide / Mount / Global](KO-Information-and-Shared-Globals). |

<!-- EXECUTION-OWNERSHIP -->

## 실행 상태와 게임 설정

이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다.

독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

GUI의 C# IDE 체크 상자는 편집기만 제어하며 엔진 실행은 제어하지 않습니다. Manager의 명시적인 세션 모듈 권한은 별도 제어입니다.

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings)
