# UO.WarMode

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

캐릭터의 전투 모드를 읽거나 쿼리합니다.

## 정확한 구문

```text
UO.WarMode() -> Integer
UO.WarMode(mode:Integer) -> Unit
```

## 매개변수

- `mode` — 옵션 Integer: 0는 비활성화되고 0이 아닌 값은 활성화됩니다. 인수가 없는 형식은 읽기만 합니다.

## 반환값

인수 없음 Integer Boolean: 1 - 현재 전투 모드의 Player, 0 - 평화 모드 / Player 없음. mode - Unit에서는 결과가 없습니다.

## 동작

- WarMode()는 Player.InWarMode를 로컬로 읽습니다. WarMode(mode)는 선택된 모드로 GameActions.ToggleWarMode를 호출합니다. Player가 없으면 요청이 실행되지 않습니다.
- 인수가 있는 양식의 결과를 변수에 할당하지 마십시오. 즉시 다시 읽는 것은 온라인 확인이 아닙니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. WarMode

캐릭터의 전투 모드를 읽거나 쿼리합니다.

WarMode()는 Player.InWarMode를 로컬로 읽습니다. WarMode(mode)는 선택된 모드로 GameActions.ToggleWarMode를 호출합니다. Player가 없으면 요청이 실행되지 않습니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `WarMode`.

#### 2. WarMode

WarMode()는 Player.InWarMode를 로컬로 읽습니다. WarMode(mode)는 선택된 모드로 GameActions.ToggleWarMode를 호출합니다. Player가 없으면 요청이 실행되지 않습니다.

인수 없음 Integer Boolean: 1 - 현재 전투 모드의 Player, 0 - 평화 모드 / Player 없음. mode - Unit에서는 결과가 없습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `WarMode`.

인수가 있는 양식의 결과를 변수에 할당하지 마십시오. 즉시 다시 읽는 것은 온라인 확인이 아닙니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 캐릭터의 전투 모드를 읽거나 쿼리합니다.
#
# 인수 없음 Integer Boolean: 1 - 현재 전투 모드의 Player, 0 - 평화 모드/아니요
# Player. mode - Unit에서는 결과가 없습니다.

Sub Main()
    # 캐릭터의 전투 모드를 읽거나 쿼리합니다.

    # 캐릭터의 전투 모드를 읽거나 쿼리합니다.
    Dim active = UO.WarMode()
    UO.Print(active)
End Sub
```

**매개변수 및 실행 설명:**

- 캐릭터의 전투 모드를 읽거나 쿼리합니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 캐릭터의 전투 모드를 읽거나 쿼리합니다.
#
# 인수 없음 Integer Boolean: 1 - 현재 전투 모드의 Player, 0 - 평화 모드/아니요
# Player. mode - Unit에서는 결과가 없습니다.

Sub Main()
    # WarMode()는 Player.InWarMode를 로컬로 읽습니다. WarMode(mode)는 다음과 같이 GameActions.ToggleWarMode를 호출합니다.
    # 선택된 모드; Player가 없으면 요청이 실행되지 않습니다.

    # WarMode()는 Player.InWarMode를 로컬로 읽습니다. WarMode(mode)는 선택된 모드로 GameActions.ToggleWarMode를 호출합니다. Player가 없으면 요청이 실행되지 않습니다.
    UO.WarMode(1)
    UO.Wait(250)
    UO.Print(UO.WarMode())
End Sub
```

**매개변수 및 실행 설명:**

- WarMode()는 Player.InWarMode를 로컬로 읽습니다. WarMode(mode)는 선택된 모드로 GameActions.ToggleWarMode를 호출합니다. Player가 없으면 요청이 실행되지 않습니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 캐릭터의 전투 모드를 읽거나 쿼리합니다.
#
# 인수 없음 Integer Boolean: 1 - 현재 전투 모드의 Player, 0 - 평화 모드/아니요
# Player. mode - Unit에서는 결과가 없습니다.

Sub Main()
    # 인수가 있는 양식의 결과를 변수에 할당하지 마십시오. 즉시 다시 읽는 것은 아닙니다.
    # 네트워크 확인입니다.

    # 인수가 있는 양식의 결과를 변수에 할당하지 마십시오. 즉시 다시 읽는 것은 온라인 확인이 아닙니다.
    Dim before = UO.WarMode()
    UO.WarMode(0)
    UO.Print(before)
End Sub
```

**매개변수 및 실행 설명:**

- 인수가 있는 양식의 결과를 변수에 할당하지 마십시오. 즉시 다시 읽는 것은 온라인 확인이 아닙니다.

---

[ru](API-UO-WarMode) · [en](API-UO-WarMode-en) · [uk](API-UO-WarMode-uk) · [de](API-UO-WarMode-de) · [fr](API-UO-WarMode-fr) · [it](API-UO-WarMode-it) · [es](API-UO-WarMode-es) · [zh-tw](API-UO-WarMode-zh-tw) · [ja](API-UO-WarMode-ja) · [ko](API-UO-WarMode-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
