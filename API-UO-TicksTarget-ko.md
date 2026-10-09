# UO.TicksTarget

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

WaitTargetObject/WaitTargetTile 및 해당 호출 셸을 통해 대상의 마지막 프로비저닝 타임스탬프를 읽습니다.

## 정확한 구문

```text
UO.TicksTarget() -> Integer
```

## 매개변수

매개변수가 없습니다.

## 반환값

Integer — 준비 당시 UO.Timer의 값(runtime 출시 후 10분의 1초). 첫 번째 준비 전에 - 0. 이는 대기 시간이 아닌 표시이며 밀리초도 아니고 ID 대상도 아닙니다.

## 동작

- 즉시 TargetToObject/TargetToTile/TargetToXYZ는 대기열을 준비하지 않으며 이 표시를 업데이트하지 않습니다.
- 일부 검색 명령은 bridge를 통해 직접 답변을 제공합니다. TicksTarget는 target 변경의 표준시가 아닙니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. TicksTarget

WaitTargetObject/WaitTargetTile 및 해당 호출 셸을 통해 대상의 마지막 프로비저닝 타임스탬프를 읽습니다.

등록된 양식:
```text
UO.TicksTarget() -> Integer
```

즉시 TargetToObject/TargetToTile/TargetToXYZ는 대기열을 준비하지 않으며 이 표시를 업데이트하지 않습니다.

테스트된 조각 C#:
```csharp
public int TicksTarget() => ticksTarget;
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `TicksTarget`.

Integer — 준비 당시 UO.Timer의 값(runtime 출시 후 10분의 1초). 첫 번째 준비 전에 - 0. 이는 대기 시간이 아닌 표시이며 밀리초도 아니고 ID 대상도 아닙니다.


## 예제

### 준비하는 순간을 기억해

```vb
# 준비하는 순간을 기억해
#
# WaitTargetObject/WaitTargetTile를 통해 대상의 마지막 준비 타임 스탬프를 읽습니다.
# 쉘을 호출합니다.
#
# Integer — 준비 당시 UO.Timer의 값(runtime 출시 후 10분의 1초).
# 첫 번째 준비 전 - 0. 이는 시간 초과가 아닌 표시이며 밀리초도 아니고 ID도 아닙니다.
# 목표.

SUB Main()
    # 논쟁이 없습니다. WaitTargetSelf는 표고를 업데이트합니다.
    # stamp는 10분의 1초 단위로 측정됩니다.

    UO.WaitTargetSelf()
    VAR stamp = UO.TicksTarget()
    UO.Print(STR(stamp))
    UO.CancelWaitTarget()
END SUB
```

**매개변수 및 실행 설명:**

- 논쟁이 없습니다. WaitTargetSelf는 표고를 업데이트합니다.
- stamp는 10분의 1초 단위로 측정됩니다.

### 경과 시간 계산

```vb
# 경과 시간 계산
#
# WaitTargetObject/WaitTargetTile를 통해 대상의 마지막 준비 타임 스탬프를 읽습니다.
# 쉘을 호출합니다.
#
# Integer — 준비 당시 UO.Timer의 값(runtime 출시 후 10분의 1초).
# 첫 번째 준비 전 - 0. 이는 시간 초과가 아닌 표시이며 밀리초도 아니고 ID도 아닙니다.
# 목표.

SUB Main()
    # WAIT=250 밀리초.
    # elapsed 마크의 불연속성으로 인해 일반적으로 250가 아닌 2 또는 3입니다.

    UO.WaitTargetObject('self')
    WAIT(250)
    VAR elapsed = UO.Timer() - UO.TicksTarget()
    UO.Print('Tenths: ' + STR(elapsed))
    UO.CancelWaitTarget()
END SUB
```

**매개변수 및 실행 설명:**

- WAIT=250 밀리초.
- elapsed 마크의 불연속성으로 인해 일반적으로 250가 아닌 2 또는 3입니다.

### 숫자 serial에 대해 동일한 시간을 보장합니다.

```vb
# 숫자 serial에 대해 동일한 시간을 보장합니다.
#
# WaitTargetObject/WaitTargetTile를 통해 대상의 마지막 준비 타임 스탬프를 읽습니다.
# 쉘을 호출합니다.
#
# Integer — 준비 당시 UO.Timer의 값(runtime 출시 후 10분의 1초).
# 첫 번째 준비 전 - 0. 이는 시간 초과가 아닌 표시이며 밀리초도 아니고 ID도 아닙니다.
# 목표.

SUB Main()
    # 당신의 캐릭터의 selfId - Integer serial.
    # 숫자 형식은 문자열 형식과 마찬가지로 표시를 업데이트합니다. TicksTarget에는 매개변수가 없습니다.

    VAR selfId = UO.Hex2Int(UO.GetSerial('self'))
    UO.WaitTargetObject(selfId)
    UO.Print(STR(UO.TicksTarget()))
    UO.CancelWaitTarget()
END SUB
```

**매개변수 및 실행 설명:**

- 당신의 캐릭터의 selfId - Integer serial.
- 숫자 형식은 문자열 형식과 마찬가지로 표시를 업데이트합니다. TicksTarget에는 매개변수가 없습니다.

---

[ru](API-UO-TicksTarget) · [en](API-UO-TicksTarget-en) · [uk](API-UO-TicksTarget-uk) · [de](API-UO-TicksTarget-de) · [fr](API-UO-TicksTarget-fr) · [it](API-UO-TicksTarget-it) · [es](API-UO-TicksTarget-es) · [zh-tw](API-UO-TicksTarget-zh-tw) · [ja](API-UO-TicksTarget-ja) · [ko](API-UO-TicksTarget-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
