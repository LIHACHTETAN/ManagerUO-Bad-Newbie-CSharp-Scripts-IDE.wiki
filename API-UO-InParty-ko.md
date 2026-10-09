# UO.InParty

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

클라이언트의 Party 상태를 기반으로 현재 그룹의 존재 여부를 확인합니다.

## 정확한 구문

```text
UO.InParty() -> Integer
```

## 매개변수

매개변수가 없습니다.

## 반환값

Integer 1 — Party에서는 0이 아닌 리더 serial가 알려져 있습니다. Integer 0 - 리더가 없습니다. 이는 참가자 수나 목록에 있는 자신의 캐릭터 지수가 아닙니다.

논리 결과입니다: 1 = TRUE, 0 = FALSE. VAR result = command(...)로 저장한 뒤 IF result = TRUE THEN 또는 IF result = 1 THEN을 사용합니다. 부정 결과는 IF result = FALSE THEN 또는 IF result = 0 THEN입니다. TRUE/FALSE에 따옴표를 쓰지 않습니다. 한 번 호출하고 결과를 저장하세요. 다시 호출하면 동작을 반복하거나 바뀐 상태를 읽을 수 있습니다.

## 동작

- 로컬 클라이언트 모델을 읽습니다. 서버에 대한 요청도 없고 기다리거나 이동하는 일도 없습니다.
- 결과는 읽는 순간을 가리킨다. WAIT 또는 다른 작업 후에 개체와 해당 플래그가 변경될 수 있습니다.
- 이 클라이언트는 비어 있지 않은 목록 줄의 수뿐만 아니라 Party.Leader를 확인합니다. 초대가 수락되면 서버 업데이트 이후 상태가 변경됩니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteClientApiCompatibility

클라이언트의 Party 상태를 기반으로 현재 그룹의 존재 여부를 확인합니다.

등록된 양식:
```text
UO.InParty() -> Integer
```

로컬 클라이언트 모델을 읽습니다. 서버에 대한 요청도 없고 기다리거나 이동하는 일도 없습니다.

테스트된 조각 C#:
```csharp
case "inparty": return new InjectionValue(bridge.InParty());
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. InParty

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

결과는 읽는 순간을 가리킨다. WAIT 또는 다른 작업 후에 개체와 해당 플래그가 변경될 수 있습니다.

테스트된 조각 C#:
```csharp
public int InParty() => Invoke(() => _world.Party.Leader != 0 ? 1 : 0);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `InParty`.

Integer 1 — Party에서는 0이 아닌 리더 serial가 알려져 있습니다. Integer 0 - 리더가 없습니다. 이는 참가자 수나 목록에 있는 자신의 캐릭터 지수가 아닙니다.


## 예제

### 그룹 가용성에 따른 분기 스크립트

```vb
# 그룹 가용성에 따른 분기 스크립트
#
# 클라이언트의 Party 상태를 기반으로 현재 그룹의 존재 여부를 확인합니다.
#
# Integer 1 — Party에서는 0이 아닌 리더 serial가 알려져 있습니다. Integer 0 - 리더가 없습니다. 이것은 숫자가 아닙니다
# 목록에 있는 자신의 캐릭터 색인이 아니라 참가자입니다.

SUB Main()
    # 논쟁이 없습니다. 현재 캐릭터의 그룹을 확인합니다.
    # 팀이 그룹을 생성하지 않으며 초대를 수락하지 않습니다.

    IF UO.InParty() THEN
        UO.Print('Party is active')
    ELSE
        UO.Print('No active party')
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 논쟁이 없습니다. 현재 캐릭터의 그룹을 확인합니다.
- 팀이 그룹을 생성하지 않으며 초대를 수락하지 않습니다.

### 상태를 한 번 저장

```vb
# 상태를 한 번 저장
#
# 클라이언트의 Party 상태를 기반으로 현재 그룹의 존재 여부를 확인합니다.
#
# Integer 1 — Party에서는 0이 아닌 리더 serial가 알려져 있습니다. Integer 0 - 리더가 없습니다. 이것은 숫자가 아닙니다
# 목록에 있는 자신의 캐릭터 색인이 아니라 참가자입니다.

SUB Main()
    # inParty — 참가자 수가 아닌 숫자 Boolean입니다.
    # 변수를 재사용해도 변경된 그룹을 다시 읽지 않습니다.

    VAR inParty = UO.InParty()
    UO.Print('Party 1/0: ' + STR(inParty))
END SUB
```

**매개변수 및 실행 설명:**

- inParty — 참가자 수가 아닌 숫자 Boolean입니다.
- 변수를 재사용해도 변경된 그룹을 다시 읽지 않습니다.

### 몇 번의 확인만으로 업데이트를 기다리세요

```vb
# 몇 번의 확인만으로 업데이트를 기다리세요
#
# 클라이언트의 Party 상태를 기반으로 현재 그룹의 존재 여부를 확인합니다.
#
# Integer 1 — Party에서는 0이 아닌 리더 serial가 알려져 있습니다. Integer 0 - 리더가 없습니다. 이것은 숫자가 아닙니다
# 목록에 있는 자신의 캐릭터 색인이 아니라 참가자입니다.

SUB Main()
    # 200 ms 동안 10 이상 일시 중지되지 않습니다. 주기는 약 2초 + 명령 실행으로 제한됩니다.
    # 기다리는 것은 초대장을 보내거나 그룹 멤버십을 보장하지 않습니다.

    VAR attempts = 0
    WHILE UO.InParty() = 0 AND attempts < 10
        WAIT(200)
        attempts = attempts + 1
    WEND
    IF UO.InParty() THEN
        UO.Print('Party state received')
    ELSE
        UO.Print('Party still absent')
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 200 ms 동안 10 이상 일시 중지되지 않습니다. 주기는 약 2초 + 명령 실행으로 제한됩니다.
- 기다리는 것은 초대장을 보내거나 그룹 멤버십을 보장하지 않습니다.

---

[ru](API-UO-InParty) · [en](API-UO-InParty-en) · [uk](API-UO-InParty-uk) · [de](API-UO-InParty-de) · [fr](API-UO-InParty-fr) · [it](API-UO-InParty-it) · [es](API-UO-InParty-es) · [zh-tw](API-UO-InParty-zh-tw) · [ja](API-UO-InParty-ja) · [ko](API-UO-InParty-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
