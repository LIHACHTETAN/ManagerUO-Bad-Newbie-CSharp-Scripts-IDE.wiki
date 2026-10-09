# UO.SetAutoSellDelay

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

자동 판매 지연을 설정하고 현재 프로필을 저장합니다.

## 정확한 구문

```text
UO.SetAutoSellDelay(Value:Any) -> Unit
```

## 매개변수

- `Value` — 필수 시간(밀리초)입니다. 음수 값은 0로 제한되고, 65535보다 큰 값은 65535 수로 제한됩니다. 0는 추가 지연을 비활성화하지만 자동 거래 자체를 비활성화하지는 않습니다.

## 반환값

Unit - 반환 값이 없습니다. 별도의 회선으로 호출한 다음 GetAutoSellDelay()를 사용하여 효과적인 설정을 읽습니다. 프로필이 없으면 setter는 아무것도 저장하지 않습니다. 이 상태의 getter는 표준 3 ms를 제공합니다.

## 동작

- 설정은 현재 프로필에 대한 일반적인 것입니다. 다른 스크립트 또는 UI의 변경 사항은 다음에 읽을 때 표시됩니다. 0은 유효한 설정이며, 데이터 누락의 징후가 아니며 이전 스크립트 캐시를 반환하는 이유가 아닙니다.
- 기본값은 3 ms입니다. 자동 작업을 보낸 후 관리자는 다음 허용 작업 시간을 설정합니다. 이전에 도착한 공급업체 목록은 이 패스로 처리되지 않습니다. getter는 대기를 유발하지 않으며 구매/판매 자체를 보내지 않습니다.
- 이는 MassMove, Drag/Drop 또는 수동 거래에 대한 지연이 아닙니다. 다음 지연을 예약할 때 새 값이 적용됩니다. 이미 할당된 순간은 다시 계산되지 않습니다.
- 기본 디렉터리:  및 
- 일반 클라이언트 host에서 이 상태 데이터는 manager.GetPersistentState에서 오며 같은 세계·프로필의 스크립트, 채팅, 매크로가 공유합니다. 한 스크립트의 전용 데이터가 아닙니다. 별도 프로세스나 명시적으로 독립된 InjectionRuntimeState는 다른 상태를 씁니다. 프로필 로드·정리로 상태가 바뀔 수 있으며 저장한 serial은 현재 세계에서 검증해야 합니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteClientApiCompatibility

자동 판매 지연을 설정하고 현재 프로필을 저장합니다.

등록된 양식:
```text
UO.SetAutoSellDelay(Value:Any) -> Unit
```

설정은 현재 프로필에 대한 일반적인 것입니다. 다른 스크립트 또는 UI의 변경 사항은 다음에 읽을 때 표시됩니다. 0은 유효한 설정이며, 데이터 누락의 징후가 아니며 이전 스크립트 캐시를 반환하는 이유가 아닙니다.

테스트된 조각 C#:
```csharp
case "setautoselldelay":
                    state.AutoSellDelay = Math.Max(0, Arg(0));
                    bridge.SetAutoSellDelay(state.AutoSellDelay);
                    return InjectionValue.Unit;
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. SetAutoSellDelay

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

기본값은 3 ms입니다. 자동 작업을 보낸 후 관리자는 다음 허용 작업 시간을 설정합니다. 이전에 도착한 공급업체 목록은 이 패스로 처리되지 않습니다. getter는 대기를 유발하지 않으며 구매/판매 자체를 보내지 않습니다.

테스트된 조각 C#:
```csharp
public void SetAutoSellDelay(int value) => Invoke(() =>
        {
            if (ProfileManager.CurrentProfile == null) return;
            ProfileManager.CurrentProfile.BackNewbieAutoSellDelay = Math.Clamp(value, 0, ushort.MaxValue);
            ProfileManager.SaveCurrentProfile();
        });
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `SetAutoSellDelay`.

Unit - 반환 값이 없습니다. 별도의 회선으로 호출한 다음 GetAutoSellDelay()를 사용하여 효과적인 설정을 읽습니다. 프로필이 없으면 setter는 아무것도 저장하지 않습니다. 이 상태의 getter는 표준 3 ms를 제공합니다.


## 예제

### 간격 350 ms 설정

```vb
# 간격 350 ms 설정
#
# 자동 판매 지연을 설정하고 현재 프로필을 저장합니다.
#
# Unit - 반환 값이 없습니다. 별도의 회선으로 전화한 후 사용하세요.
# GetAutoSellDelay()는 현재 설정을 읽습니다. setter 프로파일이 없으면 아무것도 없습니다.
# 저장합니다; 이 상태의 getter는 표준 3 ms를 제공합니다.

SUB Main()
    # Value=350 - 허용된 자동 작업 사이의 밀리초입니다.
    # 설정은 현재 프로필에 저장되며 다른 스크립트에 표시됩니다.

    UO.SetAutoSellDelay(350)
    UO.Print(STR(UO.GetAutoSellDelay()))
END SUB
```

**매개변수 및 실행 설명:**

- Value=350 - 허용된 자동 작업 사이의 밀리초입니다.
- 설정은 현재 프로필에 저장되며 다른 스크립트에 표시됩니다.

### 추가 지연 제거

```vb
# 추가 지연 제거
#
# 자동 판매 지연을 설정하고 현재 프로필을 저장합니다.
#
# Unit - 반환 값이 없습니다. 별도의 회선으로 전화한 후 사용하세요.
# GetAutoSellDelay()는 현재 설정을 읽습니다. setter 프로파일이 없으면 아무것도 없습니다.
# 저장합니다; 이 상태의 getter는 표준 3 ms를 제공합니다.

SUB Main()
    # Value=0는 독립적인 의미를 갖습니다. 0이 아닌 이전 값으로 대체되지 않습니다.
    # 지연만 변경됩니다. 규칙, 목록 및 일반 자동 거래 스위치가 설정됩니다.
    # 별도로.

    UO.SetAutoSellDelay(0)
    VAR actual = UO.GetAutoSellDelay()
    IF actual = 0 THEN
        UO.Print('Delay disabled')
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- Value=0는 독립적인 의미를 갖습니다. 0이 아닌 이전 값으로 대체되지 않습니다.
- 지연만 변경됩니다. 룰, 리스트, 일반 자동매매 스위치는 별도로 설정됩니다.

### 계산된 값을 적용

```vb
# 계산된 값을 적용
#
# 자동 판매 지연을 설정하고 현재 프로필을 저장합니다.
#
# Unit - 반환 값이 없습니다. 별도의 회선으로 전화한 후 사용하세요.
# GetAutoSellDelay()는 현재 설정을 읽습니다. setter 프로파일이 없으면 아무것도 없습니다.
# 저장합니다; 이 상태의 getter는 표준 3 ms를 제공합니다.

SUB Main()
    # requested=70000가 최대값을 초과합니다. applied는 setter의 제한 사항 이후에 프로필을 읽습니다.
    # 프로필이 로드되면 결과는 65535가 됩니다. 표준 지연으로 되돌리려면 명시적으로 호출하세요.
    # setter와 3.

    VAR requested = 70000
    UO.SetAutoSellDelay(requested)
    VAR applied = UO.GetAutoSellDelay()
    UO.Print('Requested: ' + STR(requested))
    UO.Print('Applied: ' + STR(applied))
END SUB
```

**매개변수 및 실행 설명:**

- requested=70000가 최대값을 초과합니다. applied는 setter의 제한 사항 이후에 프로필을 읽습니다.
- 프로필이 로드되면 결과는 65535가 됩니다. 표준 지연으로 되돌리려면 3를 사용하여 setter를 명시적으로 호출하세요.

---

[ru](API-UO-SetAutoSellDelay) · [en](API-UO-SetAutoSellDelay-en) · [uk](API-UO-SetAutoSellDelay-uk) · [de](API-UO-SetAutoSellDelay-de) · [fr](API-UO-SetAutoSellDelay-fr) · [it](API-UO-SetAutoSellDelay-it) · [es](API-UO-SetAutoSellDelay-es) · [zh-tw](API-UO-SetAutoSellDelay-zh-tw) · [ja](API-UO-SetAutoSellDelay-ja) · [ko](API-UO-SetAutoSellDelay-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
