# UO.SetWarMode

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

캐릭터의 전투 모드 또는 평화 모드를 요청합니다.

## 정확한 구문

```text
UO.SetWarMode(Value:Any) -> Unit
```

## 매개변수

- `Value` — 0 - 평화로운 모드; 0이 아닌 정수는 전투 모드입니다.

## 반환값

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- WarMode는 모드를 GameActions.ToggleWarMode에 전달합니다. 0는 비활성화되고 0이 아닌 값은 활성화됩니다. Player가 없으면 조치가 없습니다.
- Bridge는 게임 스트림에 요청을 보냅니다. 서버 규칙이 적용됩니다. 확인을 기다리는 내장은 없습니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteClientApiCompatibility

캐릭터의 전투 모드 또는 평화 모드를 요청합니다.

WarMode는 모드를 GameActions.ToggleWarMode에 전달합니다. 0는 비활성화되고 0이 아닌 값은 활성화됩니다. Player가 없으면 조치가 없습니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. WarMode

WarMode는 모드를 GameActions.ToggleWarMode에 전달합니다. 0는 비활성화되고 0이 아닌 값은 활성화됩니다. Player가 없으면 조치가 없습니다.

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `WarMode`.

Bridge는 게임 스트림에 요청을 보냅니다. 서버 규칙이 적용됩니다. 확인을 기다리는 내장은 없습니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 캐릭터의 전투 모드 또는 평화 모드를 요청합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 캐릭터의 전투 모드 또는 평화 모드를 요청합니다.

    # 캐릭터의 전투 모드 또는 평화 모드를 요청합니다.
    UO.SetWarMode(1)
End Sub
```

**매개변수 및 실행 설명:**

- 캐릭터의 전투 모드 또는 평화 모드를 요청합니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 캐릭터의 전투 모드 또는 평화 모드를 요청합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # WarMode는 모드를 GameActions.ToggleWarMode로 전환합니다. 0는 비활성화되고 0이 아닌 값은 모두 비활성화됩니다.
    # 포함합니다. Player가 없으면 조치가 없습니다.

    # WarMode는 모드를 GameActions.ToggleWarMode에 전달합니다. 0는 비활성화되고 0이 아닌 값은 활성화됩니다. Player가 없으면 조치가 없습니다.
    UO.SetWarMode(0)
End Sub
```

**매개변수 및 실행 설명:**

- WarMode는 모드를 GameActions.ToggleWarMode에 전달합니다. 0는 비활성화되고 0이 아닌 값은 활성화됩니다. Player가 없으면 조치가 없습니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 캐릭터의 전투 모드 또는 평화 모드를 요청합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # Bridge는 게임 스트림에 요청을 보냅니다. 서버 규칙이 적용됩니다. 내장 대기
    # 확인이 없습니다.

    # Bridge는 게임 스트림에 요청을 보냅니다. 서버 규칙이 적용됩니다. 확인을 기다리는 내장은 없습니다.
    ApplyMode(1)
End Sub

Sub ApplyMode(mode)
    # mode는 별도의 인수로 전달됩니다.
    UO.SetWarMode(mode)
End Sub
```

**매개변수 및 실행 설명:**

- Bridge는 게임 스트림에 요청을 보냅니다. 서버 규칙이 적용됩니다. 확인을 기다리는 내장은 없습니다.

---

[ru](API-UO-SetWarMode) · [en](API-UO-SetWarMode-en) · [uk](API-UO-SetWarMode-uk) · [de](API-UO-SetWarMode-de) · [fr](API-UO-SetWarMode-fr) · [it](API-UO-SetWarMode-it) · [es](API-UO-SetWarMode-es) · [zh-tw](API-UO-SetWarMode-zh-tw) · [ja](API-UO-SetWarMode-ja) · [ko](API-UO-SetWarMode-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
