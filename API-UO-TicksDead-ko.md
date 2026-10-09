# UO.TicksDead

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

처음으로 인지된 죽음을 읽거나 표시합니다.

## 정확한 구문

```text
UO.TicksDead() -> Integer
```

## 매개변수

매개변수가 없습니다.

## 반환값

Integer - UO.Timer는 원래 0였던 runtime의 시작 부분부터 10분의 1초입니다. 사망자 수나 사망 기간이 아닙니다.

## 동작

- 각 호출에서 bridge.Dead()!=0 및 ticksDead==0인 경우 Timer()를 저장합니다. 그렇지 않으면 이전 ticksDead를 반환합니다. 부활 후에는 이 방법으로 필드가 재설정되지 않습니다.
- 이는 서버 이벤트의 정확한 시간이 아니라 관찰된 사망 시점의 첫 번째 TicksDead 호출의 타임스탬프입니다. 처음 10분의 1초 안에 0의 값이 재설정될 수 있습니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. TicksDead

처음으로 인지된 죽음을 읽거나 표시합니다.

각 호출에서 bridge.Dead()!=0 및 ticksDead==0인 경우 Timer()를 저장합니다. 그렇지 않으면 이전 ticksDead를 반환합니다. 부활 후에는 이 방법으로 필드가 재설정되지 않습니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `TicksDead`.

#### 2. Timer

각 호출에서 bridge.Dead()!=0 및 ticksDead==0인 경우 Timer()를 저장합니다. 그렇지 않으면 이전 ticksDead를 반환합니다. 부활 후에는 이 방법으로 필드가 재설정되지 않습니다.

Integer - UO.Timer는 원래 0였던 runtime의 시작 부분부터 10분의 1초입니다. 사망자 수나 사망 기간이 아닙니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `Timer`.

이는 서버 이벤트의 정확한 시간이 아니라 관찰된 사망 시점의 첫 번째 TicksDead 호출의 타임스탬프입니다. 처음 10분의 1초 안에 0의 값이 재설정될 수 있습니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 처음으로 인지된 죽음을 읽거나 표시합니다.
#
# Integer - UO.Timer는 원래 0였던 runtime의 시작 부분부터 10분의 1초입니다. 사망자 수도 아니고
# 사망 기간.

Sub Main()
    # 처음으로 인지된 죽음을 읽거나 표시합니다.

    # 처음으로 인지된 죽음을 읽거나 표시합니다.
    UO.Print(UO.TicksDead())
End Sub
```

**매개변수 및 실행 설명:**

- 처음으로 인지된 죽음을 읽거나 표시합니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 처음으로 인지된 죽음을 읽거나 표시합니다.
#
# Integer - UO.Timer는 원래 0였던 runtime의 시작 부분부터 10분의 1초입니다. 사망자 수도 아니고
# 사망 기간.

Sub Main()
    # 각 호출에서 bridge.Dead()!=0 및 ticksDead==0인 경우 Timer()를 저장합니다. 그렇지 않으면 반환
    # 이전 ticksDead. 부활 후에는 이 방법으로 필드가 재설정되지 않습니다.

    # 각 호출에서 bridge.Dead()!=0 및 ticksDead==0인 경우 Timer()를 저장합니다. 그렇지 않으면 이전 ticksDead를 반환합니다. 부활 후에는 이 방법으로 필드가 재설정되지 않습니다.
    If UO.IsDead() Then
        Dim stamp = UO.TicksDead()
        UO.Print(UO.Timer() - stamp)
    End If
End Sub
```

**매개변수 및 실행 설명:**

- 각 호출에서 bridge.Dead()!=0 및 ticksDead==0인 경우 Timer()를 저장합니다. 그렇지 않으면 이전 ticksDead를 반환합니다. 부활 후에는 이 방법으로 필드가 재설정되지 않습니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 처음으로 인지된 죽음을 읽거나 표시합니다.
#
# Integer - UO.Timer는 원래 0였던 runtime의 시작 부분부터 10분의 1초입니다. 사망자 수도 아니고
# 사망 기간.

Sub Main()
    # 이는 서버의 정확한 시간이 아닌 관찰된 사망 시점의 TicksDead의 첫 번째 호출 표시입니다.
    # 이벤트. 처음 10분의 1초 안에 0의 값이 재설정될 수 있습니다.

    # 이는 서버 이벤트의 정확한 시간이 아니라 관찰된 사망 시점의 첫 번째 TicksDead 호출의 타임스탬프입니다. 처음 10분의 1초 안에 0의 값이 재설정될 수 있습니다.
    Dim before = UO.TicksDead()
    UO.Wait(500)
    UO.Print(before = UO.TicksDead())
End Sub
```

**매개변수 및 실행 설명:**

- 이는 서버 이벤트의 정확한 시간이 아니라 관찰된 사망 시점의 첫 번째 TicksDead 호출의 타임스탬프입니다. 처음 10분의 1초 안에 0의 값이 재설정될 수 있습니다.

---

[ru](API-UO-TicksDead) · [en](API-UO-TicksDead-en) · [uk](API-UO-TicksDead-uk) · [de](API-UO-TicksDead-de) · [fr](API-UO-TicksDead-fr) · [it](API-UO-TicksDead-it) · [es](API-UO-TicksDead-es) · [zh-tw](API-UO-TicksDead-zh-tw) · [ja](API-UO-TicksDead-ja) · [ko](API-UO-TicksDead-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
