[Українська](Hover-Cards-and-Info-Bar) · [Русский](RU-Hover-Cards-and-Info-Bar) · [English](EN-Hover-Cards-and-Info-Bar) · [Deutsch](DE-Hover-Cards-and-Info-Bar) · [Français](FR-Hover-Cards-and-Info-Bar) · [Italiano](IT-Hover-Cards-and-Info-Bar) · [Español](ES-Hover-Cards-and-Info-Bar) · [繁體中文](ZH-TW-Hover-Cards-and-Info-Bar) · [日本語](JA-Hover-Cards-and-Info-Bar) · [한국어](KO-Hover-Cards-and-Info-Bar)

# 호버 카드 및 Info Bar


## 마우스를 올려 놓은 카드

월드 호버 카드는 다음을 지원합니다.

- 캐릭터와 생물;
- 세상에 있는 물건들;
- backpack 및 중첩된 컨테이너;
- 장착된 아이템과 종이인형;
- 정적, 다중 및 토지 타일.

## 카드 설정

- 지연된 출현;
- 가로 행 또는 세로 열;
- 배경색 및 투명도;
- 텍스트의 글꼴, 크기, 색상 및 투명도;
- 실제 내용에 따른 자동 너비;
- 표시할 필드를 선택합니다.

사용 가능한 필드에는 이름, serial, graphic/body/타일 ID, hue, 금액, XYZ, 컨테이너 및 레이어가 포함됩니다. 항목은 서버가 실제로 클라이언트에 보낸 OPL 속성을 표시할 수도 있습니다.

## 서버 이름

serial 개체의 경우 클라이언트는 호버 지연이 지속된 후 안전한 단일 이름 요청을 할 수 있습니다. 결과는 일반적인 클릭으로 나타나는 서명과 일치합니다. 요청 빈도는 제한되어 있습니다. 현재 세션 내에서 개체당 30초당 한 번만 가능합니다.

정적, 다중 및 랜드 타일의 경우 서버 serial가 없으므로 클라이언트 TileData에서 사용 가능한 이름이 사용됩니다. 이름이 없으면 카드에 유형과 ID이 표시됩니다.

## 지역 아이템 시그니처

**Label item...** 명령을 사용하면 최대 120 문자 길이의 자체 라벨을 저장할 수 있습니다.

1. world-호버/타이포그래피 설정을 엽니다.
2. **라벨 항목...**을 누르세요.
3. 항목을 선택하십시오.
4. 서명을 입력하세요.

빈 줄은 서명을 제거합니다. 이 작업은 서버에 있는 항목의 이름을 바꾸지 않습니다. 값은 serial의 클라이언트 프로필에만 저장됩니다.

## 무기와 방어구의 속성

카드는 클라이언트가 사용할 수 있는 데이터만 표시할 수 있습니다.

1. 확장된 상태/서버 데이터;
2. 서버 OPL 아이템;
3. 알려진 고객 기준 데이터
4. `N/A` 데이터가 없는 경우.

서버가 보내지 않는 숨겨진 서버 속성은 검색할 수 없습니다. 클라이언트는 이를 추측으로 대체해서는 안 됩니다.

## Info 바

Info Bar는 25 문자 값을 지원하고 백분율을 안전하게 계산합니다. 쉽게 읽을 수 있도록:

- 외부 프레임이 있습니다.
- 값은 수직 경계로 구분됩니다.
- 각 셀의 너비는 텍스트를 기준으로 계산됩니다.
- 텍스트는 구분 기호를 넘어서는 안 됩니다.
- 너비가 줄어들면 값이 추가 행에 전송되거나 추가됩니다.

무기 데미지 범위는 서버나 클라이언트 데이터가 있는 경우에만 장착 후 표시됩니다. 범위를 결정할 수 없는 경우 0이나 줄임표 대신 `N/A`가 표시됩니다.

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [API](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes)
