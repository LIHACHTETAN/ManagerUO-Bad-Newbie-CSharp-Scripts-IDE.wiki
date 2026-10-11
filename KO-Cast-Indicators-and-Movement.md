[Українська](Cast-Indicators-and-Movement) · [Русский](RU-Cast-Indicators-and-Movement) · [English](EN-Cast-Indicators-and-Movement) · [Deutsch](DE-Cast-Indicators-and-Movement) · [Français](FR-Cast-Indicators-and-Movement) · [Italiano](IT-Cast-Indicators-and-Movement) · [Español](ES-Cast-Indicators-and-Movement) · [繁體中文](ZH-TW-Cast-Indicators-and-Movement) · [日本語](JA-Cast-Indicators-and-Movement) · [한국어](KO-Cast-Indicators-and-Movement)

# 캐스팅 및 이동 표시기


## 지표 그룹

설정은 세 가지 소스로 구분됩니다.

- **내 캐릭터** – 나만의 캐릭터
- **다른 플레이어** - 표준 인간/엘프/가고일 몸체 및 파티 참가자를 포함한 다른 플레이어
- **NPC / 몬스터** - 생물과 몬스터.

이렇게 분리하면 NPC 설정이 일반 플레이어에 적용되지 않습니다.

## 크기와 위치

- 길이: `0–200`;
- 하나의 길이 단위는 하나의 픽셀과 같습니다.
- `0` 표시기를 완전히 숨깁니다.
- 두께: `3–18` 픽셀;
- 위치: 개체의 왼쪽, 오른쪽, 위 또는 아래.

주문 서명은 실제 표시기 직사각형에 연결되어 있으며 측정된 글리프 너비를 고려합니다. 글꼴, 배율 또는 비율을 변경한 후에는 이전 위치에 남아 있어서는 안 됩니다.

## 카스트의 정의

클라이언트는 사용 가능한 모바일 음성 신호, 주문 그룹 및 동작 코드를 결합합니다. 일반적으로 캐릭터에 대한 데이터가 더 많습니다. 다른 플레이어 및 NPC의 경우 결과는 서버에서 실제로 보낸 패킷과 애니메이션에 따라 달라집니다.

## 타이밍

Magery 서클 1–8과 Necromancy, Chivalry, Bushido, Ninjitsu, Spellweaving, Mysticism 및 Mastery 그룹에 대해 별도의 값을 사용할 수 있습니다. 서버별 기능에는 개별 기간 조정이 필요할 수 있습니다.

## 관찰 범위

다른 개체의 표시기는 클라이언트에 실제로 표시되는 개체와 타일의 가시 범위 설정을 기반으로 합니다. 장애물 회피 슬라이더는 캐스트 스캔 반경이 아닙니다.

## 장애물 피하기

**장애물 검색 거리** 슬라이더는 스케줄러가 통과하는 데 사용할 수 있는 추가 `1–5` 셀의 최대 수를 설정합니다.

연산:

1. 먼저 직접 경로와 최소 경로를 확인합니다.
2. 차단할 때 측면, 수직 및 대각선 옵션을 고려합니다.
3. 필요한 경우 뒤로 물러서거나 완전히 후진할 수 있습니다.
4. 예비 구역 내에서 이동 가능한 최단 경로를 선택합니다.
5. 각 단계 전에 세상을 다시 확인합니다.
6. 장애물이나 위치가 변경된 경우 경로를 다시 계산합니다.

`5` 값은 필수 5셀 후크는 아니지만 추가 검색을 위한 상한값입니다. 한 단계로 충분하면 짧은 옵션이 선택됩니다.

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [API](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes)
