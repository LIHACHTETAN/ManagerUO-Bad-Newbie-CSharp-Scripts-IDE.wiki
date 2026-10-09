# UO.Track

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

돌아올 장소의 로컬 방향 화살표를 표시·삭제합니다. Tracking 기술, 생물 검색, 캐릭터 이동은 하지 않습니다.

## 정확한 구문

```text
UO.Track() -> Unit
UO.Track(flag:Any) -> Unit
UO.Track(flagRaw:Any, x:Any, y:Any) -> Unit
```

## 매개변수

- `flag` — 0은 로컬 화살표 삭제, 다른 정수는 표시. Track()/Track(1)은 현재 X/Y, Track(1,x,y)는 지정점. Track(0,x,y)는 좌표 무시. 인수 2개 형식은 등록되지 않았습니다.
- `flagRaw` — 0은 로컬 화살표 삭제, 다른 정수는 표시. Track()/Track(1)은 현재 X/Y, Track(1,x,y)는 지정점. Track(0,x,y)는 좌표 무시. 인수 2개 형식은 등록되지 않았습니다.
- `x` — 현재 지도 셀 좌표로 픽셀이 아닙니다. Z나 지도 인수 없음. 유효 지점을 선택하세요. 통과 가능성·경로 검사나 움직이는 대상 추적은 하지 않습니다.
- `y` — 현재 지도 셀 좌표로 픽셀이 아닙니다. Z나 지도 인수 없음. 유효 지점을 선택하세요. 통과 가능성·경로 검사나 움직이는 대상 추적은 하지 않습니다.

## 반환값

Unit: 값, Boolean, 이동 성공을 반환하지 않습니다. 로컬 표시만 변경됩니다.

## 동작

- Track(0)은 서버 화살표를 지우지 않습니다. 그래픽 없이도 보관하고 열면 표시합니다. 그래픽 닫기는 보존, 연결 해제는 삭제. 서버는 자체 화살표를 옮기거나 지울 수 있습니다. 좌표는 도달 가능성 증명이 아닙니다.
- 현재 지도 셀 좌표로 픽셀이 아닙니다. Z나 지도 인수 없음. 유효 지점을 선택하세요. 통과 가능성·경로 검사나 움직이는 대상 추적은 하지 않습니다.
- 0은 로컬 화살표 삭제, 다른 정수는 표시. Track()/Track(1)은 현재 X/Y, Track(1,x,y)는 지정점. Track(0,x,y)는 좌표 무시. 인수 2개 형식은 등록되지 않았습니다.

### 내부 함수: 호출부터 결과까지

SessionCharacterPanels는 완전한 패킷을 검사해 세션 스레드에 저장합니다. bridge는 그래픽 없이 읽습니다. GetProfile은0xB8을 보내25ms 간격 최대3초 대기. Track은 별도 표시를 갱신. ProfileGump/QuestArrowGump는 같은 데이터를 표시하며 화살표는 GetGumpsCount에서 제외됩니다.

#### 1. Track

돌아올 장소의 로컬 방향 화살표를 표시·삭제합니다. Tracking 기술, 생물 검색, 캐릭터 이동은 하지 않습니다.

Unit: 값, Boolean, 이동 성공을 반환하지 않습니다. 로컬 표시만 변경됩니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 함수 `Track`.

#### 2. SessionCharacterPanels

Track(0)은 서버 화살표를 지우지 않습니다. 그래픽 없이도 보관하고 열면 표시합니다. 그래픽 닫기는 보존, 연결 해제는 삭제. 서버는 자체 화살표를 옮기거나 지울 수 있습니다. 좌표는 도달 가능성 증명이 아닙니다.

SessionCharacterPanels는 완전한 패킷을 검사해 세션 스레드에 저장합니다. bridge는 그래픽 없이 읽습니다. GetProfile은0xB8을 보내25ms 간격 최대3초 대기. Track은 별도 표시를 갱신. ProfileGump/QuestArrowGump는 같은 데이터를 표시하며 화살표는 GetGumpsCount에서 제외됩니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/SessionCharacterPanels.cs`; 함수 `SessionCharacterPanels`.

Unit: 값, Boolean, 이동 성공을 반환하지 않습니다. 로컬 표시만 변경됩니다.


## 예제

### 직접 사용

```vb
# 직접 사용
#
# 돌아올 장소의 로컬 방향 화살표를 표시·삭제합니다. Tracking 기술, 생물 검색, 캐릭터 이동은 하지 않습니다.
#
# Unit: 값, Boolean, 이동 성공을 반환하지 않습니다. 로컬 표시만 변경됩니다.

SUB Main()
    # Track()은 현재 귀환 지점을 기억하며 캐릭터를 따라가지 않습니다.

    UO.Track()
END SUB
```

**매개변수 및 실행 설명:**

- Track()은 현재 귀환 지점을 기억하며 캐릭터를 따라가지 않습니다.

### 게임 조건

```vb
# 게임 조건
#
# 돌아올 장소의 로컬 방향 화살표를 표시·삭제합니다. Tracking 기술, 생물 검색, 캐릭터 이동은 하지 않습니다.
#
# Unit: 값, Boolean, 이동 성공을 반환하지 않습니다. 로컬 표시만 변경됩니다.

SUB Main()
    # 1450,1690 표시 후 한 셀 이내이면Track(0)으로 제거합니다. 자신의 좌표로 바꾸세요.

    VAR x = 1450
    VAR y = 1690
    UO.Track(1, x, y)
    IF UO.GetDistance(x, y) <= 1 THEN
        UO.Track(0)
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 1450,1690 표시 후 한 셀 이내이면Track(0)으로 제거합니다. 자신의 좌표로 바꾸세요.

### 전체 보조 함수

```vb
# 전체 보조 함수
#
# 돌아올 장소의 로컬 방향 화살표를 표시·삭제합니다. Tracking 기술, 생물 검색, 캐릭터 이동은 하지 않습니다.
#
# Unit: 값, Boolean, 이동 성공을 반환하지 않습니다. 로컬 표시만 변경됩니다.

SUB Main()
    # MarkIfDistant는 두 셀보다 멀면 표시, 아니면 제거. 이동·도착 대기는 없습니다.

    MarkIfDistant(1450, 1690)
END SUB

SUB MarkIfDistant(x, y)
    IF UO.GetDistance(x, y) > 2 THEN
        UO.Track(1, x, y)
    ELSE
        UO.Track(0)
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- MarkIfDistant는 두 셀보다 멀면 표시, 아니면 제거. 이동·도착 대기는 없습니다.

---

[ru](API-UO-Track) · [en](API-UO-Track-en) · [uk](API-UO-Track-uk) · [de](API-UO-Track-de) · [fr](API-UO-Track-fr) · [it](API-UO-Track-it) · [es](API-UO-Track-es) · [zh-tw](API-UO-Track-zh-tw) · [ja](API-UO-Track-ja) · [ko](API-UO-Track-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
