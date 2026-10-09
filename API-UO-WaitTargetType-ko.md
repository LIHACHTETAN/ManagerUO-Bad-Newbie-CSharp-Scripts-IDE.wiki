# UO.WaitTargetType

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

graphic/hue에서 항목을 검색하여 다음 대상의 대기열에 배치합니다.

## 정확한 구문

```text
UO.WaitTargetType(type:Any) -> Unit
UO.WaitTargetType(type:Any, color:Any) -> Unit
```

## 매개변수

- `type` — Graphic/type Integer, hex-문자열 또는 type라는 이름으로 설치됩니다. 이것은 serial 품목이 아닙니다.
- `color` — 옵션 Integer hue; 기본적으로 -1는 모든 색상입니다.

## 반환값

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- 범위: 재귀 검색 기능이 있는 배낭. Bridge.FindType는 발견된 serial를 반환합니다. serial>0일 때 bridge.WaitTargetObject라고 합니다. 이러한 방법은 runtime TicksTarget를 직접 업데이트하지 않습니다.
- 항목 없음 - 메시지 및 CancelNextTarget. 검색은 일반 FindItem/FoundItems를 변경할 수 있습니다. 팀은 발견된 항목을 사용하지 않으며 cursor를 기다리지 않습니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. WaitTargetType

graphic/hue에서 항목을 검색하여 다음 대상의 대기열에 배치합니다.

범위: 재귀 검색 기능이 있는 배낭. Bridge.FindType는 발견된 serial를 반환합니다. serial>0일 때 bridge.WaitTargetObject라고 합니다. 이러한 방법은 runtime TicksTarget를 직접 업데이트하지 않습니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `WaitTargetType`.

#### 2. FindType

범위: 재귀 검색 기능이 있는 배낭. Bridge.FindType는 발견된 serial를 반환합니다. serial>0일 때 bridge.WaitTargetObject라고 합니다. 이러한 방법은 runtime TicksTarget를 직접 업데이트하지 않습니다.

항목 없음 - 메시지 및 CancelNextTarget. 검색은 일반 FindItem/FoundItems를 변경할 수 있습니다. 팀은 발견된 항목을 사용하지 않으며 cursor를 기다리지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `FindType`.

#### 3. WaitTargetObject

항목 없음 - 메시지 및 CancelNextTarget. 검색은 일반 FindItem/FoundItems를 변경할 수 있습니다. 팀은 발견된 항목을 사용하지 않으며 cursor를 기다리지 않습니다.

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `WaitTargetObject`.

항목 없음 - 메시지 및 CancelNextTarget. 검색은 일반 FindItem/FoundItems를 변경할 수 있습니다. 팀은 발견된 항목을 사용하지 않으며 cursor를 기다리지 않습니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# graphic/hue에서 항목을 검색하여 다음 대상의 대기열에 배치합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # graphic/hue에서 항목을 검색하여 다음 대상의 대기열에 배치합니다.

    # graphic/hue에서 항목을 검색하여 다음 대상의 대기열에 배치합니다.
    UO.WaitTargetType("0x0E21")
End Sub
```

**매개변수 및 실행 설명:**

- graphic/hue에서 항목을 검색하여 다음 대상의 대기열에 배치합니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# graphic/hue에서 항목을 검색하여 다음 대상의 대기열에 배치합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 범위: 재귀 검색 기능이 있는 배낭. Bridge.FindType는 발견된 serial를 반환합니다. ~에
    # serial>0는 bridge.WaitTargetObject에 의해 호출됩니다. 이러한 방법은 runtime를 직접 업데이트하지 않습니다.
    # TicksTarget.

    # 범위: 재귀 검색 기능이 있는 배낭. Bridge.FindType는 발견된 serial를 반환합니다. serial>0일 때 bridge.WaitTargetObject라고 합니다. 이러한 방법은 runtime TicksTarget를 직접 업데이트하지 않습니다.
    UO.WaitTargetType("0x0E21", -1)
End Sub
```

**매개변수 및 실행 설명:**

- 범위: 재귀 검색 기능이 있는 배낭. Bridge.FindType는 발견된 serial를 반환합니다. serial>0일 때 bridge.WaitTargetObject라고 합니다. 이러한 방법은 runtime TicksTarget를 직접 업데이트하지 않습니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# graphic/hue에서 항목을 검색하여 다음 대상의 대기열에 배치합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 항목 없음 - 메시지 및 CancelNextTarget. 검색은 일반 FindItem/FoundItems를 변경할 수 있습니다.
    # 팀은 발견된 항목을 사용하지 않으며 cursor를 기다리지 않습니다.

    # 항목 없음 - 메시지 및 CancelNextTarget. 검색은 일반 FindItem/FoundItems를 변경할 수 있습니다. 팀은 발견된 항목을 사용하지 않으며 cursor를 기다리지 않습니다.
    UO.WaitTargetType("0x0E21", -1)
    UO.Print(UO.Waiting())
    UO.CancelWaitTarget()
End Sub
```

**매개변수 및 실행 설명:**

- 항목 없음 - 메시지 및 CancelNextTarget. 검색은 일반 FindItem/FoundItems를 변경할 수 있습니다. 팀은 발견된 항목을 사용하지 않으며 cursor를 기다리지 않습니다.

---

[ru](API-UO-WaitTargetType) · [en](API-UO-WaitTargetType-en) · [uk](API-UO-WaitTargetType-uk) · [de](API-UO-WaitTargetType-de) · [fr](API-UO-WaitTargetType-fr) · [it](API-UO-WaitTargetType-it) · [es](API-UO-WaitTargetType-es) · [zh-tw](API-UO-WaitTargetType-zh-tw) · [ja](API-UO-WaitTargetType-ja) · [ko](API-UO-WaitTargetType-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
