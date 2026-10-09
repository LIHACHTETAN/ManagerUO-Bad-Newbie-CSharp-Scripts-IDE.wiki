# UO.UseItemOnMobile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

캐릭터의 타겟을 준비하고 아이템을 사용합니다.

## 정확한 구문

```text
UO.UseItemOnMobile(ItemSerial:Any, TargetSerial:Any) -> Unit
```

## 매개변수

- `ItemSerial` — Serial/ID 개체: Integer, 숫자/hex 문자열 또는 설정된 별칭(예: "lasttarget"). 이것은 graphic/type가 아닙니다. 조치를 취하기 전에 로드된 개체를 확인하십시오.
- `TargetSerial` — Serial/ID 개체: Integer, 숫자/hex 문자열 또는 설정된 별칭(예: "lasttarget"). 이것은 graphic/type가 아닙니다. 조치를 취하기 전에 로드된 개체를 확인하십시오.

## 반환값

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- ExecuteClientApiCompatibility는 먼저 bridge.WaitTargetObject(TargetSerial)를 호출한 다음 bridge.UseObject(ItemSerial)를 호출합니다. 인수는 교환되지 않습니다. 이러한 직접 bridge 호출은 runtime TicksTarget/TicksUse를 업데이트하지 않습니다.
- 대상/아이템 종류를 확인하지 않으며 cursor를 기다리지 않습니다. 사용하기 전에 대상을 준비하면 빠르게 도착하는 target가 누락되는 것을 방지할 수 있지만 서버는 여전히 작업의 유효성을 판단합니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteClientApiCompatibility

캐릭터의 타겟을 준비하고 아이템을 사용합니다.

ExecuteClientApiCompatibility는 먼저 bridge.WaitTargetObject(TargetSerial)를 호출한 다음 bridge.UseObject(ItemSerial)를 호출합니다. 인수는 교환되지 않습니다. 이러한 직접 bridge 호출은 runtime TicksTarget/TicksUse를 업데이트하지 않습니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. WaitTargetObject

ExecuteClientApiCompatibility는 먼저 bridge.WaitTargetObject(TargetSerial)를 호출한 다음 bridge.UseObject(ItemSerial)를 호출합니다. 인수는 교환되지 않습니다. 이러한 직접 bridge 호출은 runtime TicksTarget/TicksUse를 업데이트하지 않습니다.

대상/아이템 종류를 확인하지 않으며 cursor를 기다리지 않습니다. 사용하기 전에 대상을 준비하면 빠르게 도착하는 target가 누락되는 것을 방지할 수 있지만 서버는 여전히 작업의 유효성을 판단합니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `WaitTargetObject`.

#### 3. UseObject

대상/아이템 종류를 확인하지 않으며 cursor를 기다리지 않습니다. 사용하기 전에 대상을 준비하면 빠르게 도착하는 target가 누락되는 것을 방지할 수 있지만 서버는 여전히 작업의 유효성을 판단합니다.

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `UseObject`.

대상/아이템 종류를 확인하지 않으며 cursor를 기다리지 않습니다. 사용하기 전에 대상을 준비하면 빠르게 도착하는 target가 누락되는 것을 방지할 수 있지만 서버는 여전히 작업의 유효성을 판단합니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 캐릭터의 타겟을 준비하고 아이템을 사용합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 캐릭터의 타겟을 준비하고 아이템을 사용합니다.

    # 캐릭터의 타겟을 준비하고 아이템을 사용합니다.
    UO.UseItemOnMobile("0x40001234", "self")
End Sub
```

**매개변수 및 실행 설명:**

- 캐릭터의 타겟을 준비하고 아이템을 사용합니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 캐릭터의 타겟을 준비하고 아이템을 사용합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # ExecuteClientApiCompatibility는 먼저 bridge.WaitTargetObject(TargetSerial)를 호출한 다음
    # bridge.UseObject(ItemSerial). 인수는 교환되지 않습니다. 이러한 직접 bridge 호출은
    # runtime TicksTarget/TicksUse를 업데이트합니다.

    # ExecuteClientApiCompatibility는 먼저 bridge.WaitTargetObject(TargetSerial)를 호출한 다음 bridge.UseObject(ItemSerial)를 호출합니다. 인수는 교환되지 않습니다. 이러한 직접 bridge 호출은 runtime TicksTarget/TicksUse를 업데이트하지 않습니다.
    Dim item = UO.GetSerial("lastobject")
    Dim mobile = UO.GetSerial("lasttarget")
    If UO.Exists(item) And UO.Exists(mobile) Then
        UO.UseItemOnMobile(item, mobile)
    End If
End Sub
```

**매개변수 및 실행 설명:**

- ExecuteClientApiCompatibility는 먼저 bridge.WaitTargetObject(TargetSerial)를 호출한 다음 bridge.UseObject(ItemSerial)를 호출합니다. 인수는 교환되지 않습니다. 이러한 직접 bridge 호출은 runtime TicksTarget/TicksUse를 업데이트하지 않습니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 캐릭터의 타겟을 준비하고 아이템을 사용합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 대상/아이템 종류를 확인하지 않으며 cursor를 기다리지 않습니다. 사용 전 타겟 준비
    # 빠르게 도착한 target를 전달하는 것을 방지하지만 서버는 여전히 유효성을 확인합니다.
    # 행동.

    # 대상/아이템 종류를 확인하지 않으며 cursor를 기다리지 않습니다. 사용하기 전에 대상을 준비하면 빠르게 도착하는 target가 누락되는 것을 방지할 수 있지만 서버는 여전히 작업의 유효성을 판단합니다.
    Dim item = UO.GetSerial("lastobject")
    If UO.Exists(item) Then
        UO.UseItemOnMobile(item, "self")
        UO.Print(UO.Waiting())
    End If
End Sub
```

**매개변수 및 실행 설명:**

- 대상/아이템 종류를 확인하지 않으며 cursor를 기다리지 않습니다. 사용하기 전에 대상을 준비하면 빠르게 도착하는 target가 누락되는 것을 방지할 수 있지만 서버는 여전히 작업의 유효성을 판단합니다.

---

[ru](API-UO-UseItemOnMobile) · [en](API-UO-UseItemOnMobile-en) · [uk](API-UO-UseItemOnMobile-uk) · [de](API-UO-UseItemOnMobile-de) · [fr](API-UO-UseItemOnMobile-fr) · [it](API-UO-UseItemOnMobile-it) · [es](API-UO-UseItemOnMobile-es) · [zh-tw](API-UO-UseItemOnMobile-zh-tw) · [ja](API-UO-UseItemOnMobile-ja) · [ko](API-UO-UseItemOnMobile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
