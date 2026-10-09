# UO.StealthCnt

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

캐릭터의 로컬 스텔스 오프셋 카운터를 읽습니다.

## 정확한 구문

```text
UO.StealthCnt() -> Integer
```

## 매개변수

매개변수가 없습니다.

## 반환값

Integer — IsHidden 통화 사이에 누적된 max(abs(deltaX),abs(deltaY)) 양. 이는 보장된 stealth 서버 단계 수나 남은 한도가 아닙니다.

## 동작

- Player가 없거나 Player가 숨겨지지 않은 경우 count=0를 재설정하고 현재 X/Y(또는 -1)를 저장합니다. 스텔스 시 이전에 저장된 X/Y와 비교하여 오프셋을 추가하고 좌표를 업데이트합니다.
- 카운터는 읽혀지면서 변경됩니다. 통화 간 앞뒤 이동을 건너뛸 수 있습니다. X/Y 없이 Z를 변경해도 카운터가 증가하지 않습니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. StealthCnt

캐릭터의 로컬 스텔스 오프셋 카운터를 읽습니다.

Integer — IsHidden 통화 사이에 누적된 max(abs(deltaX),abs(deltaY)) 양. 이는 보장된 stealth 서버 단계 수나 남은 한도가 아닙니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `StealthCnt`.

카운터는 읽혀지면서 변경됩니다. 통화 간 앞뒤 이동을 건너뛸 수 있습니다. X/Y 없이 Z를 변경해도 카운터가 증가하지 않습니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 캐릭터의 로컬 스텔스 오프셋 카운터를 읽습니다.
#
# Integer — IsHidden 통화 사이에 누적된 max(abs(deltaX),abs(deltaY)) 양. 이것은 아니다
# 서버 stealth 단계 수를 보장하며 남은 제한은 없습니다.

Sub Main()
    # 캐릭터의 로컬 스텔스 오프셋 카운터를 읽습니다.

    # 캐릭터의 로컬 스텔스 오프셋 카운터를 읽습니다.
    UO.Print(UO.StealthCnt())
End Sub
```

**매개변수 및 실행 설명:**

- 캐릭터의 로컬 스텔스 오프셋 카운터를 읽습니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 캐릭터의 로컬 스텔스 오프셋 카운터를 읽습니다.
#
# Integer — IsHidden 통화 사이에 누적된 max(abs(deltaX),abs(deltaY)) 양. 이것은 아니다
# 서버 stealth 단계 수를 보장하며 남은 제한은 없습니다.

Sub Main()
    # Player가 없거나 Player가 숨겨지지 않은 경우 count=0를 재설정하고 현재 X/Y(또는 -1)를 저장합니다.
    # 스텔스 시 이전에 저장된 X/Y와 비교하여 오프셋 및 업데이트를 추가합니다.
    # 좌표.

    # Player가 없거나 Player가 숨겨지지 않은 경우 count=0를 재설정하고 현재 X/Y(또는 -1)를 저장합니다. 스텔스 시 이전에 저장된 X/Y와 비교하여 오프셋을 추가하고 좌표를 업데이트합니다.
    Dim before = UO.StealthCnt()
    UO.Wait(500)
    UO.Print(UO.StealthCnt() - before)
End Sub
```

**매개변수 및 실행 설명:**

- Player가 없거나 Player가 숨겨지지 않은 경우 count=0를 재설정하고 현재 X/Y(또는 -1)를 저장합니다. 스텔스 시 이전에 저장된 X/Y와 비교하여 오프셋을 추가하고 좌표를 업데이트합니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 캐릭터의 로컬 스텔스 오프셋 카운터를 읽습니다.
#
# Integer — IsHidden 통화 사이에 누적된 max(abs(deltaX),abs(deltaY)) 양. 이것은 아니다
# 서버 stealth 단계 수를 보장하며 남은 제한은 없습니다.

Sub Main()
    # 카운터는 읽혀지면서 변경됩니다. 통화 간 앞뒤 이동을 건너뛸 수 있습니다.
    # X/Y 없이 Z를 변경해도 카운터가 증가하지 않습니다.

    # 카운터는 읽혀지면서 변경됩니다. 통화 간 앞뒤 이동을 건너뛸 수 있습니다. X/Y 없이 Z를 변경해도 카운터가 증가하지 않습니다.
    If UO.Hidden() Then
        UO.Print(UO.StealthCnt())
    Else
        UO.Print(UO.StealthCnt())
    End If
End Sub
```

**매개변수 및 실행 설명:**

- 카운터는 읽혀지면서 변경됩니다. 통화 간 앞뒤 이동을 건너뛸 수 있습니다. X/Y 없이 Z를 변경해도 카운터가 증가하지 않습니다.

---

[ru](API-UO-StealthCnt) · [en](API-UO-StealthCnt-en) · [uk](API-UO-StealthCnt-uk) · [de](API-UO-StealthCnt-de) · [fr](API-UO-StealthCnt-fr) · [it](API-UO-StealthCnt-it) · [es](API-UO-StealthCnt-es) · [zh-tw](API-UO-StealthCnt-zh-tw) · [ja](API-UO-StealthCnt-ja) · [ko](API-UO-StealthCnt-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
