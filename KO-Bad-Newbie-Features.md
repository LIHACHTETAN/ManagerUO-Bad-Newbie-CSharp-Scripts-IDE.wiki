[Українська](Bad-Newbie-Features) · [Русский](RU-Bad-Newbie-Features) · [English](EN-Bad-Newbie-Features) · [Deutsch](DE-Bad-Newbie-Features) · [Français](FR-Bad-Newbie-Features) · [Italiano](IT-Bad-Newbie-Features) · [Español](ES-Bad-Newbie-Features) · [繁體中文](ZH-TW-Bad-Newbie-Features) · [日本語](JA-Bad-Newbie-Features) · [한국어](KO-Bad-Newbie-Features)

# BadNewbie: 기능 개요




**옵션 → BadNewbie** 섹션에는 인터페이스, 세계 표시, 이동 및 자동화에 대한 고급 설정이 결합되어 있습니다. 변경 사항은 **적용**을 통해 적용되고 프로필에 저장됩니다.

## 능력 책에서 바로가기 꺼내기

마우스 왼쪽 버튼으로 주문서, 전투 능력 책 또는 종족 능력 책에서 사용할 수 있는 아이콘을 끌어냅니다. 분리된 바로가기는 커서를 따라 움직입니다. 원하는 위치에서 버튼을 놓으면 배치됩니다.

책을 옮기려면 테두리를 끌거나 `Alt`를 누른 상태로 끕니다. 프로필에서 창 이동에 `Alt`가 필요하도록 설정했다면 테두리를 끌 때도 키를 누르고 있어야 합니다.

## 이동 및 가시성

- 체력 검사를 무시합니다.
- 타일의 가시 범위;
- 다양한 반경, 두께, 색상을 지닌 영토선;
- 자동 장애물 회피;
- 순회 `1–5`를 계산하기 위한 추가 셀 공급.

<!-- CLIENT-AUTO-CLOSE-DOORS -->
## 문 자동 닫기

**Options → BadNewbie → 이동 및 가시성**에서 **Close doors behind me**를 켜고 **Close-door delay (ms)**를 0~5,000밀리초로 설정합니다. 클라이언트는 이동 중에 직접 연 문을 추적하고 캐릭터가 문간을 벗어나면 닫기 요청을 보냅니다. 서버가 문이 열린 상태를 알려 줄 때까지 기다리며 열린 문짝이 다른 칸으로 이동하는 경우도 반영합니다. 캐릭터가 너무 멀리 이동하면 닫기가 생략될 수 있습니다. 기본 지연 시간은 0밀리초입니다.

스크립트로 이동할 때는 [UO.AutoCloseDoors](KO-UO-Topic-gameplay-settings#uo-autoclosedoors)와 [UO.AutoCloseDoorDelayMs](KO-UO-Topic-gameplay-settings#uo-autoclosedoordelayms)를 참고하세요.

**구현** `Project_Full/src/ClassicUO.Client/Game/UI/Gumps/OptionsGump.cs:3595` · `Project_Full/src/ClassicUO.Client/Game/GameObjects/PlayerMobile.cs:453` · `Project_Full/src/ClassicUO.Client/Game/GameObjects/PlayerMobile.cs:604`

## 캐스트 표시기

- 캐릭터에 대한 별도의 설정
- 다른 플레이어에 대한 별도의 설정;
- NPC와 몬스터에 대한 별도의 설정;
- 왼쪽, 오른쪽, 위쪽 또는 아래쪽 위치;
- `0–200` 픽셀 길이 및 조정 가능한 두께;
- 별도의 색상, 글꼴 및 서명 크기;
- Magery 서클 및 추가 학교의 타이밍.

## 타이포그래피

인터페이스 텍스트 그룹, 일지, 채팅, 세계, 이름, 손상, 툴팁 및 카스트의 글꼴, 크기 및 색상을 독립적으로 구성할 수 있습니다. 사용자 정의 `.ttf`/`.otf`는 `Fonts`에서 로드됩니다.

## 월드 호버

호버 카드는 서버 이름, 로컬 캡션, serial, graphic/body, hue, 수량, 좌표, 컨테이너, 레이어 및 사용 가능한 개체 속성을 표시할 수 있습니다. 조정 가능한 지연, 레이아웃, 배경, 투명도 및 텍스트.

## Info 바

25 캐릭터 게임 매개변수가 지원됩니다. 셀은 내용별로 측정되고 구분 기호로 구분되며 너비가 감소함에 따라 줄 바꿈됩니다. 무기의 경우 사용 가능한 피해 범위가 표시됩니다. 사용 가능한 데이터가 없으면 가상 값 대신 `N/A`가 사용됩니다.

## 품목 자동화

- AutoLoot;
- AutoBuy;
- AutoSell;
- graphic, hue, 수량, 가격 및 이름에 대한 규칙;
- 게임 타겟을 통해 개체를 선택합니다.

## 실험적 설정

플래그 저장은 **Apply**를 통해 수행됩니다. 이 그룹에는 표준 단축키, 자동 문 열림, 자동 이동 클릭 및 기타 추가 클라이언트 기능 관리도 포함됩니다.

자세한 내용:

- [글꼴 및 색상](KO-Typography-and-Fonts)
- [호버 카드 및 Info Bar](KO-Hover-Cards-and-Info-Bar)
- [캐스트 표시 및 움직임](KO-Cast-Indicators-and-Movement)
- [설정 및 프로필](KO-Settings-and-Profiles)

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [API](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes)

## 붕대와 물약 표시기

Options → BadNewbie → 붕대와 물약 표시기에서 활성화, 색상, 표시 시간을 설정합니다. 공통 위치는 위쪽 주문 표시기 → 내 표시기 위치에서 왼쪽, 오른쪽, 위, 아래로 지정합니다. 길이가 0이면 모든 막대가 숨겨집니다. 활성 막대와 설명은 서로 겹치지 않습니다.

붕대는 치료 대상을 선택한 뒤 예상 치료 시간을 표시합니다. 물약은 설정된 시간 동안 아이템 사용을 표시합니다. 주문을 시전하지 않을 때도 두 표시기는 독립적으로 작동합니다. Manager의 BadNewbie 설정에서도 같은 값을 선택한 프로필에 저장할 수 있습니다.

<!-- CLIENT-ACTION-INDICATOR-LIMITS -->
각 슬라이더의 범위는 100~20,000밀리초입니다. 새 프로필의 기본값은 붕대 6,000밀리초, 물약 1,000밀리초입니다. 이 설정은 막대가 표시되는 시간을 조정합니다. 실제 치유 시간과 재사용 대기 시간은 서버가 결정합니다.

**구현** `Project_Full/src/ClassicUO.Client/Game/Constants.cs:89` · `Project_Full/src/ClassicUO.Client/Configuration/Profile.cs:452` · `Project_Full/src/ClassicUO.Client/Game/UI/Gumps/OptionsGump.cs:3759`

## 지도에 표시되는 플레이어의 집

클라이언트 지도 메뉴에서 Loaded house footprints 또는 Manager에서 불러온 집을 켭니다. 서버에서 받은 일반 집과 사용자 지정 집의 윤곽, 내부 빈 공간, 모양 변경을 표시합니다. 두 지도는 같은 집 정보를 사용합니다.

서버에서 아직 전송하지 않은 먼 집은 알 수 없습니다. EnhancedMap 연결은 지원되는 참가자 정보를 교환하며 게임 세계의 모든 집을 자동으로 내려받지는 않습니다.
