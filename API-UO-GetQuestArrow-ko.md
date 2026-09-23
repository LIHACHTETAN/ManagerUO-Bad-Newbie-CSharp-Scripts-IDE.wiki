# UO.GetQuestArrow

**ClassicUO / Basic IDE**

[Home](Home) · [API](Runtime-API-Alphabetical-Index) · [Commands](Runtime-API-Alphabetical-Index)

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

서버 퀘스트 화살표 좌표를 읽습니다. Track의 로컬 화살표와 다릅니다.

## 정확한 구문

```text
UO.GetQuestArrow() -> Array
UO.GetQuestArrow(point:Any) -> Array
```

## 매개변수

- `point` — 선택적인 이전 인수. UO.GetQuestArrow(point)는 point를 읽거나 쓰지 않습니다. UO.GetQuestArrow()와 반환 배열을 쓰세요.

## 반환값

Array [exists,x,y], 정수 3개. [0]은 존재 시1/true, 없으면0/false; [1] X, [2] Y. 없으면[0,0,0]. 논리값은 [0]만이며 배열 전체가 아닙니다. 여러 화살표면 첫 저장된 것을 읽고 ID 선택은 없습니다.

## 동작

- Track(0)은 서버 화살표를 지우지 않습니다. 그래픽 없이도 보관하고 열면 표시합니다. 그래픽 닫기는 보존, 연결 해제는 삭제. 서버는 자체 화살표를 옮기거나 지울 수 있습니다. 좌표는 도달 가능성 증명이 아닙니다.
- 현재 지도 셀 좌표로 픽셀이 아닙니다. Z나 지도 인수 없음. 유효 지점을 선택하세요. 통과 가능성·경로 검사나 움직이는 대상 추적은 하지 않습니다.
- 선택적인 이전 인수. UO.GetQuestArrow(point)는 point를 읽거나 쓰지 않습니다. UO.GetQuestArrow()와 반환 배열을 쓰세요.

### 내부 함수: 호출부터 결과까지

SessionCharacterPanels는 완전한 패킷을 검사해 세션 스레드에 저장합니다. bridge는 그래픽 없이 읽습니다. GetProfile은0xB8을 보내25ms 간격 최대3초 대기. Track은 별도 표시를 갱신. ProfileGump/QuestArrowGump는 같은 데이터를 표시하며 화살표는 GetGumpsCount에서 제외됩니다.

#### 1. GetQuestArrow

서버 퀘스트 화살표 좌표를 읽습니다. Track의 로컬 화살표와 다릅니다.

Array [exists,x,y], 정수 3개. [0]은 존재 시1/true, 없으면0/false; [1] X, [2] Y. 없으면[0,0,0]. 논리값은 [0]만이며 배열 전체가 아닙니다. 여러 화살표면 첫 저장된 것을 읽고 ID 선택은 없습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 함수 `GetQuestArrow`.

#### 2. SessionCharacterPanels

Track(0)은 서버 화살표를 지우지 않습니다. 그래픽 없이도 보관하고 열면 표시합니다. 그래픽 닫기는 보존, 연결 해제는 삭제. 서버는 자체 화살표를 옮기거나 지울 수 있습니다. 좌표는 도달 가능성 증명이 아닙니다.

SessionCharacterPanels는 완전한 패킷을 검사해 세션 스레드에 저장합니다. bridge는 그래픽 없이 읽습니다. GetProfile은0xB8을 보내25ms 간격 최대3초 대기. Track은 별도 표시를 갱신. ProfileGump/QuestArrowGump는 같은 데이터를 표시하며 화살표는 GetGumpsCount에서 제외됩니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/SessionCharacterPanels.cs`; 함수 `SessionCharacterPanels`.

Array [exists,x,y], 정수 3개. [0]은 존재 시1/true, 없으면0/false; [1] X, [2] Y. 없으면[0,0,0]. 논리값은 [0]만이며 배열 전체가 아닙니다. 여러 화살표면 첫 저장된 것을 읽고 ID 선택은 없습니다.


## 예제

### 직접 사용

```vb
# 직접 사용
#
# 서버 퀘스트 화살표 좌표를 읽습니다. Track의 로컬 화살표와 다릅니다.
#
# Array [exists,x,y], 정수 3개. [0]은 존재 시1/true, 없으면0/false; [1] X, [2] Y. 없으면[0,0,0]. 논리값은 [0]만이며
# 배열 전체가 아닙니다. 여러 화살표면 첫 저장된 것을 읽고 ID 선택은 없습니다.

SUB Main()
    # [0] 확인 후 [1]/[2]를 X/Y로 씁니다. 배열은 serial이나 Boolean이 아닙니다.

    VAR arrow = UO.GetQuestArrow()
    IF arrow[0] = TRUE THEN
        UO.Print(CStr(arrow[1]) + ", " + CStr(arrow[2]))
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- [0] 확인 후 [1]/[2]를 X/Y로 씁니다. 배열은 serial이나 Boolean이 아닙니다.

### 게임 조건

```vb
# 게임 조건
#
# 서버 퀘스트 화살표 좌표를 읽습니다. Track의 로컬 화살표와 다릅니다.
#
# Array [exists,x,y], 정수 3개. [0]은 존재 시1/true, 없으면0/false; [1] X, [2] Y. 없으면[0,0,0]. 논리값은 [0]만이며
# 배열 전체가 아닙니다. 여러 화살표면 첫 저장된 것을 읽고 ID 선택은 없습니다.

SUB Main()
    # 서버 지점을 Track에 복사할 뿐 이동하지 않으며 이후 서버 변경을 따라가지 않습니다.

    VAR arrow = UO.GetQuestArrow()
    IF arrow[0] = 1 THEN
        UO.Track(1, arrow[1], arrow[2])
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 서버 지점을 Track에 복사할 뿐 이동하지 않으며 이후 서버 변경을 따라가지 않습니다.

### 전체 보조 함수

```vb
# 전체 보조 함수
#
# 서버 퀘스트 화살표 좌표를 읽습니다. Track의 로컬 화살표와 다릅니다.
#
# Array [exists,x,y], 정수 3개. [0]은 존재 시1/true, 없으면0/false; [1] X, [2] Y. 없으면[0,0,0]. 논리값은 [0]만이며
# 배열 전체가 아닙니다. 여러 화살표면 첫 저장된 것을 읽고 ID 선택은 없습니다.

SUB Main()
    # ArrowDistance는 GetDistance(x,y), 화살표 없으면−1. 두 셀 이내이면 로컬 Track만 제거합니다.

    VAR distance = ArrowDistance()
    IF distance >= 0 AND distance <= 2 THEN
        UO.Track(0)
    END IF
END SUB

FUNCTION ArrowDistance()
    VAR arrow = UO.GetQuestArrow()
    IF arrow[0] = 0 THEN
        RETURN -1
    END IF
    RETURN UO.GetDistance(arrow[1], arrow[2])
END FUNCTION
```

**매개변수 및 실행 설명:**

- ArrowDistance는 GetDistance(x,y), 화살표 없으면−1. 두 셀 이내이면 로컬 Track만 제거합니다.

[Русский](API-UO-GetQuestArrow) · [English](API-UO-GetQuestArrow-en) · [Українська](API-UO-GetQuestArrow-uk) · [Deutsch](API-UO-GetQuestArrow-de) · [Français](API-UO-GetQuestArrow-fr) · [Italiano](API-UO-GetQuestArrow-it) · [Español](API-UO-GetQuestArrow-es) · [繁體中文](API-UO-GetQuestArrow-zh-tw) · [日本語](API-UO-GetQuestArrow-ja) · [한국어](API-UO-GetQuestArrow-ko)
