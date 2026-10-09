# UO.GetAutoSellDelay

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

고객 프로필에서 현재 자동 판매 지연을 읽습니다.

## 정확한 구문

```text
UO.GetAutoSellDelay() -> Any
```

## 매개변수

매개변수가 없습니다.

## 반환값

Integer - 현재 지연(밀리초)입니다. setter에 의해 기록되는 값은 0...65535로 제한됩니다. 0는 추가 지연이 없음을 의미합니다. 이것은 실수가 아닙니다. 로드된 프로필이 없으면 3가 반환됩니다. 읽기는 항목 수량을 반환하거나 거래를 확인하지 않습니다.

## 동작

- 설정은 현재 프로필에 대한 일반적인 것입니다. 다른 스크립트 또는 UI의 변경 사항은 다음에 읽을 때 표시됩니다. 0은 유효한 설정이며, 데이터 누락의 징후가 아니며 이전 스크립트 캐시를 반환하는 이유가 아닙니다.
- 기본값은 3 ms입니다. 자동 작업을 보낸 후 관리자는 다음 허용 작업 시간을 설정합니다. 이전에 도착한 공급업체 목록은 이 패스로 처리되지 않습니다. getter는 대기를 유발하지 않으며 구매/판매 자체를 보내지 않습니다.
- 이는 MassMove, Drag/Drop 또는 수동 거래에 대한 지연이 아닙니다. 다음 지연을 예약할 때 새 값이 적용됩니다. 이미 할당된 순간은 다시 계산되지 않습니다.
- 기본 디렉터리:  및 

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ExecuteClientApiCompatibility

고객 프로필에서 현재 자동 판매 지연을 읽습니다. 이 단계에서는 `GetAutoSellDelay`가 호출됩니다. 설정은 현재 프로필에 대한 일반적인 것입니다. 다른 스크립트 또는 UI의 변경 사항은 다음에 읽을 때 표시됩니다. 0은 유효한 설정이며, 데이터 누락의 징후가 아니며 이전 스크립트 캐시를 반환하는 이유가 아닙니다. 기본값은 3 ms입니다. 자동 작업을 보낸 후 관리자는 다음 허용 작업 시간을 설정합니다. 이전에 도착한 공급업체 목록은 이 패스로 처리되지 않습니다. getter는 대기를 유발하지 않으며 구매/판매 자체를 보내지 않습니다. 이는 MassMove, Drag/Drop 또는 수동 거래에 대한 지연이 아닙니다. 다음 지연을 예약할 때 새 값이 적용됩니다. 이미 할당된 순간은 다시 계산되지 않습니다. 기본 디렉터리:  및 

```csharp
case "getautoselldelay":
                    return new InjectionValue(bridge.GetAutoSellDelay());
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. GetAutoSellDelay

`GetAutoSellDelay` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public int GetAutoSellDelay() => Invoke(() => ProfileManager.CurrentProfile?.BackNewbieAutoSellDelay ?? 3);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetAutoSellDelay`.

외부 명령의 결과: Integer - 현재 지연(밀리초). setter에 의해 기록되는 값은 0...65535로 제한됩니다. 0는 추가 지연이 없음을 의미합니다. 이것은 실수가 아닙니다. 로드된 프로필이 없으면 3가 반환됩니다. 읽기는 항목 수량을 반환하거나 거래를 확인하지 않습니다.


## 예제

### 현재 지연 표시

```vb
# 현재 지연 표시
#
# 고객 프로필에서 현재 자동 판매 지연을 읽습니다.
#
# Integer - 현재 지연(밀리초)입니다. setter에 의해 기록되는 값은 0...65535로 제한됩니다. 0는 추가 지연이 없음을 의미합니다. 이것은 실수가
# 아닙니다. 로드된 프로필이 없으면 3가 반환됩니다. 읽기는 항목 수량을 반환하거나 거래를 확인하지 않습니다.

SUB Main()
    # 논쟁이 없습니다. delay — 밀리초 단위의 시간입니다.
    # 값은 호출 당시의 프로필을 반영합니다. 저장된 VAR는 나중에 업데이트되지 않습니다.

    # 논쟁이 없습니다. delay — 밀리초 단위의 시간입니다.
    VAR delay = UO.GetAutoSellDelay()
    UO.Print('Delay ms: ' + STR(delay))
END SUB
```

**매개변수 및 실행 설명:**

- 논쟁이 없습니다. delay — 밀리초 단위의 시간입니다.
- 값은 호출 당시의 프로필을 반영합니다. 저장된 VAR는 나중에 업데이트되지 않습니다.

### 설정 변경 및 제한값 읽기

```vb
# 설정 변경 및 제한값 읽기
#
# 고객 프로필에서 현재 자동 판매 지연을 읽습니다.
#
# Integer - 현재 지연(밀리초)입니다. setter에 의해 기록되는 값은 0...65535로 제한됩니다. 0는 추가 지연이 없음을 의미합니다. 이것은 실수가
# 아닙니다. 로드된 프로필이 없으면 3가 반환됩니다. 읽기는 항목 수량을 반환하거나 거래를 확인하지 않습니다.

SUB Main()
    # setter는 70000 ms를 수신합니다. 허용되는 최대값은 65535입니다. 이 예에서는 프로필 설정을 변경합니다.
    # 프로필이 로드될 때 actual에는 65535가 포함되어야 합니다. Getter는 원래 인수 70000가 아닌 실제 제약된 값을 반환합니다.

    # setter는 70000 ms를 수신합니다. 허용되는 최대값은 65535입니다. 이 예에서는 프로필 설정을 변경합니다.
    UO.SetAutoSellDelay(70000)
    VAR actual = UO.GetAutoSellDelay()
    UO.Print(STR(actual))
END SUB
```

**매개변수 및 실행 설명:**

- setter는 70000 ms를 수신합니다. 허용되는 최대값은 65535입니다. 이 예에서는 프로필 설정을 변경합니다.
- 프로필이 로드될 때 actual에는 65535가 포함되어야 합니다. Getter는 원래 인수 70000가 아닌 실제 제약된 값을 반환합니다.

### 0 지연 시간과 0이 아닌 지연 시간 구별

```vb
# 0 지연 시간과 0이 아닌 지연 시간 구별
#
# 고객 프로필에서 현재 자동 판매 지연을 읽습니다.
#
# Integer - 현재 지연(밀리초)입니다. setter에 의해 기록되는 값은 0...65535로 제한됩니다. 0는 추가 지연이 없음을 의미합니다. 이것은 실수가
# 아닙니다. 로드된 프로필이 없으면 3가 반환됩니다. 읽기는 항목 수량을 반환하거나 거래를 확인하지 않습니다.

SUB Main()
    # 0은 명시적으로 확인됩니다. 이 예에서는 프로필을 변경하지 않습니다.
    # 대기 시간이 0이라고 해서 작업이 완료되었음을 의미하는 것은 아닙니다. 거래 결과는 게임오브젝트를 확인하세요.

    # 0은 명시적으로 확인됩니다. 이 예에서는 프로필을 변경하지 않습니다.
    VAR current = UO.GetAutoSellDelay()
    IF current = 0 THEN
        UO.Print('No additional delay')
    ELSE
        UO.Print('Delay: ' + STR(current) + ' ms')
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 0은 명시적으로 확인됩니다. 이 예에서는 프로필을 변경하지 않습니다.
- 대기 시간이 0이라고 해서 작업이 완료되었음을 의미하는 것은 아닙니다. 거래 결과는 게임오브젝트를 확인하세요.

---

[ru](API-UO-GetAutoSellDelay) · [en](API-UO-GetAutoSellDelay-en) · [uk](API-UO-GetAutoSellDelay-uk) · [de](API-UO-GetAutoSellDelay-de) · [fr](API-UO-GetAutoSellDelay-fr) · [it](API-UO-GetAutoSellDelay-it) · [es](API-UO-GetAutoSellDelay-es) · [zh-tw](API-UO-GetAutoSellDelay-zh-tw) · [ja](API-UO-GetAutoSellDelay-ja) · [ko](API-UO-GetAutoSellDelay-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
