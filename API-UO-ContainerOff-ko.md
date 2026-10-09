# UO.ContainerOff

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

지정된 수신 컨테이너 runtime를 재설정합니다.

## 정확한 구문

```text
UO.ContainerOff() -> Unit
```

## 매개변수

매개변수가 없습니다.

## 반환값

Unit - 반환 값이 없습니다.

## 동작

- UnsetReceivingContainer를 호출하고 State.ReceivingContainer=0를 씁니다. 명시적 할당이 없는 다음 Grab 작업은 가능한 경우 백팩을 사용합니다. 항목이 이동하지 않으며 컨테이너 창이 닫히지 않습니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. UnsetReceivingContainer

지정된 수신 컨테이너 runtime를 재설정합니다. 이 단계에서는 `UnsetReceivingContainer`가 호출됩니다. UnsetReceivingContainer를 호출하고 State.ReceivingContainer=0를 씁니다. 명시적 할당이 없는 다음 Grab 작업은 가능한 경우 배낭을 사용합니다. 항목이 이동하지 않으며 컨테이너 창이 닫히지 않습니다.

```csharp
public void UnsetReceivingContainer() => bridge.UnsetReceivingContainer();
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `UnsetReceivingContainer`.

#### 2. UnsetReceivingContainer

`UnsetReceivingContainer` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. `ReceivingContainer`의 상태를 읽거나 변경합니다.

```csharp
public void UnsetReceivingContainer() => State.ReceivingContainer = 0;
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `UnsetReceivingContainer`.

외부 명령의 결과: Unit - 반환 값이 없습니다.


## 예제

### 할당 재설정

```vb
# 할당 재설정
#
# 지정된 수신 컨테이너 runtime를 재설정합니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # ReceivingContainer 상태는 0가 됩니다.

    # ReceivingContainer 상태는 0가 됩니다.
    UO.ContainerOff()
END SUB
```

**매개변수 및 실행 설명:**

- ReceivingContainer 상태는 0가 됩니다.

### 할당 후 재설정

```vb
# 할당 후 재설정
#
# 지정된 수신 컨테이너 runtime를 재설정합니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # 할당이 지워졌습니다. 해당 작업은 콘텐츠를 이동하지 않습니다.

    # 할당이 지워졌습니다. 해당 작업은 콘텐츠를 이동하지 않습니다.
    UO.SetReceivingContainer('backpack')
    UO.ContainerOff()
END SUB
```

**매개변수 및 실행 설명:**

- 할당이 지워졌습니다. 해당 작업은 콘텐츠를 이동하지 않습니다.

### 재설정

```vb
# 재설정
#
# 지정된 수신 컨테이너 runtime를 재설정합니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # null 상태에서는 반복적인 재설정이 가능합니다.

    # null 상태에서는 반복적인 재설정이 가능합니다.
    UO.ContainerOff()
    UO.ContainerOff()
END SUB
```

**매개변수 및 실행 설명:**

- null 상태에서는 반복적인 재설정이 가능합니다.

---

[ru](API-UO-ContainerOff) · [en](API-UO-ContainerOff-en) · [uk](API-UO-ContainerOff-uk) · [de](API-UO-ContainerOff-de) · [fr](API-UO-ContainerOff-fr) · [it](API-UO-ContainerOff-it) · [es](API-UO-ContainerOff-es) · [zh-tw](API-UO-ContainerOff-zh-tw) · [ja](API-UO-ContainerOff-ja) · [ko](API-UO-ContainerOff-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
