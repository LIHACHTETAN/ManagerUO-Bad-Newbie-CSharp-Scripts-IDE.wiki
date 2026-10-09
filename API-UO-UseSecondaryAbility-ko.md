# UO.UseSecondaryAbility

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

추가 무기 능력을 소환합니다.

## 정확한 구문

```text
UO.UseSecondaryAbility() -> Unit
```

## 매개변수

매개변수가 없습니다.

## 반환값

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- UseSecondaryAbility는 Invoke를 통해 GameActions.UseSecondaryAbility(_world)를 전송합니다. 반환된 수락 표시가 없습니다. 활성 능력은 별도로 확인됩니다.
- 예제에서 WAIT는 스크립트 일시 중지만 지정합니다. 일시 중지가 끝났다고 해서 서버가 요청을 완료했음을 증명하는 것은 아닙니다.
- GameActions는 선택 비트 0x80을 토글합니다. 이미 선택한 능력이면 ID 0을 보내고 선택을 해제합니다. 아니면 양쪽 선택 비트를 지운 뒤 선택한 ID를 보내고 로컬에서 선택합니다. 반복 호출은 능력을 끌 수 있습니다. 로컬 변경은 공격 성공이나 서버 확인이 아닙니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteClientApiCompatibility

추가 무기 능력을 소환합니다.

UseSecondaryAbility는 Invoke를 통해 GameActions.UseSecondaryAbility(_world)를 전송합니다. 반환된 수락 표시가 없습니다. 활성 능력은 별도로 확인됩니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. UseSecondaryAbility

UseSecondaryAbility는 Invoke를 통해 GameActions.UseSecondaryAbility(_world)를 전송합니다. 반환된 수락 표시가 없습니다. 활성 능력은 별도로 확인됩니다.

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `UseSecondaryAbility`.

#### 3. UseSecondaryAbility

GameActions는 선택 비트 0x80을 토글합니다. 이미 선택한 능력이면 ID 0을 보내고 선택을 해제합니다. 아니면 양쪽 선택 비트를 지운 뒤 선택한 ID를 보내고 로컬에서 선택합니다. 반복 호출은 능력을 끌 수 있습니다. 로컬 변경은 공격 성공이나 서버 확인이 아닙니다.

GameActions는 선택 비트 0x80을 토글합니다. 이미 선택한 능력이면 ID 0을 보내고 선택을 해제합니다. 아니면 양쪽 선택 비트를 지운 뒤 선택한 ID를 보내고 로컬에서 선택합니다. 반복 호출은 능력을 끌 수 있습니다. 로컬 변경은 공격 성공이나 서버 확인이 아닙니다.

프로젝트 소스: `src/ClassicUO.Client/Game/GameActions.cs`; 기능 `UseSecondaryAbility`.

예제에서 WAIT는 스크립트 일시 중지만 지정합니다. 일시 중지가 끝났다고 해서 서버가 요청을 완료했음을 증명하는 것은 아닙니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 추가 무기 능력을 소환합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 추가 무기 능력을 소환합니다.

    # 추가 무기 능력을 소환합니다.
    UO.UseSecondaryAbility()
End Sub
```

**매개변수 및 실행 설명:**

- 추가 무기 능력을 소환합니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 추가 무기 능력을 소환합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # UseSecondaryAbility는 Invoke를 통해 GameActions.UseSecondaryAbility(_world)를 전송합니다.
    # 반환된 수락 표시가 없습니다. 활성 능력은 별도로 확인됩니다.

    # UseSecondaryAbility는 Invoke를 통해 GameActions.UseSecondaryAbility(_world)를 전송합니다. 반환된 수락 표시가 없습니다. 활성 능력은 별도로 확인됩니다.
    UO.Print(UO.GetWeaponAbilities())
    UO.UseSecondaryAbility()
End Sub
```

**매개변수 및 실행 설명:**

- UseSecondaryAbility는 Invoke를 통해 GameActions.UseSecondaryAbility(_world)를 전송합니다. 반환된 수락 표시가 없습니다. 활성 능력은 별도로 확인됩니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 추가 무기 능력을 소환합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 예제에서 WAIT는 스크립트 일시 중지만 지정합니다. 일시 중지가 끝났다고 해서 요청이 완료되었음을 증명하는 것은 아닙니다.
    # 서버.

    # 예제에서 WAIT는 스크립트 일시 중지만 지정합니다. 일시 중지가 끝났다고 해서 서버가 요청을 완료했음을 증명하는 것은 아닙니다.
    UO.UseSecondaryAbility()
    UO.Print(UO.GetActiveAbility())
End Sub
```

**매개변수 및 실행 설명:**

- 예제에서 WAIT는 스크립트 일시 중지만 지정합니다. 일시 중지가 끝났다고 해서 서버가 요청을 완료했음을 증명하는 것은 아닙니다.

---

[ru](API-UO-UseSecondaryAbility) · [en](API-UO-UseSecondaryAbility-en) · [uk](API-UO-UseSecondaryAbility-uk) · [de](API-UO-UseSecondaryAbility-de) · [fr](API-UO-UseSecondaryAbility-fr) · [it](API-UO-UseSecondaryAbility-it) · [es](API-UO-UseSecondaryAbility-es) · [zh-tw](API-UO-UseSecondaryAbility-zh-tw) · [ja](API-UO-UseSecondaryAbility-ja) · [ko](API-UO-UseSecondaryAbility-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
