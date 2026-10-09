# UO.Dye

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

전송된 컬러링 아이템을 사용합니다. 두 번째 인수를 사용하면 wait-target 개체를 미리 설정합니다.

## 정확한 구문

```text
UO.Dye(dyeObject:Any) -> Unit
UO.Dye(dyeObject:Any, target:Any) -> Unit
```

## 매개변수

- `dyeObject` — Serial 개체 또는 지원되는 이름 self/backpack/lasttarget/저장된 개체; 숫자 문자열과 0x 문자열은 runtime에서 허용됩니다.
- `target` — 다음 타겟의 선택적 객체/serial입니다. 두 번째 인수가 없으면 새 목표가 설정되지 않습니다.

## 반환값

Unit - 반환 값이 없습니다.

## 동작

- 2인수 형식은 먼저 WaitTargetObject(target)를 호출한 다음 UseObject(dyeObject)를 호출합니다. 단일 인수 형식은 주어만 사용합니다. 이는 조치를 보내는 것입니다. 색상, 색상권, 합계는 서버에 의해 결정됩니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ExecuteLegacyManualAlias

전송된 컬러링 아이템을 사용합니다. 두 번째 인수를 사용하면 wait-target 개체를 미리 설정합니다. 이 단계에서는 `WaitTargetObject`, `UseObject`, `GetLastObject`가 호출됩니다. 2인수 형식은 먼저 WaitTargetObject(target)를 호출한 다음 UseObject(dyeObject)를 호출합니다. 단일 인수 형식은 주어만 사용합니다. 이는 조치를 보내는 것입니다. 색상, 색상권, 합계는 서버에 의해 결정됩니다.

```csharp
case "dye":
                    if (arguments.Length > 1) bridge.WaitTargetObject(Arg(1));
                    bridge.UseObject(Arg(0, bridge.GetLastObject()));
                    break;
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteLegacyManualAlias`.

#### 2. WaitTargetObject

`WaitTargetObject` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. 이 단계에서는 `QueueTarget`가 호출됩니다.

```csharp
public void WaitTargetObject(int id) => _manager.QueueTarget((uint)id, _cancellationToken);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `WaitTargetObject`.

#### 3. WaitTargetObject

`WaitTargetObject` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. 이 단계에서는 `QueueTarget`가 호출됩니다.

```csharp
public void WaitTargetObject(int id1, int id2)
        {
            _manager.QueueTarget((uint)id1, _cancellationToken);
            _manager.QueueTarget((uint)id2, _cancellationToken);
        }
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `WaitTargetObject`.

#### 4. UseObject

`UseObject` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public void UseObject(int id) => Invoke(() => GameActions.DoubleClick(_world, (uint)id));
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `UseObject`.

#### 5. GetLastObject

`GetLastObject` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public int GetLastObject() => Invoke(() => (int)_world.LastObject);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetLastObject`.

외부 명령의 결과: Unit - 반환 값이 없습니다.


## 예제

### 컬러링 아이템 사용

```vb
# 컬러링 아이템 사용
#
# 전송된 컬러링 아이템을 사용합니다. 두 번째 인수를 사용하면 wait-target 개체를 미리 설정합니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # 단일 인수 호출은 대상을 지정하지 않습니다.

    # 단일 인수 호출은 대상을 지정하지 않습니다.
    VAR dye = UO.LastObject()
    IF UO.Exists(dye) THEN
        UO.Dye(dye)
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 단일 인수 호출은 대상을 지정하지 않습니다.

### 선택한 대상에 색상을 지정합니다.

```vb
# 선택한 대상에 색상을 지정합니다.
#
# 전송된 컬러링 아이템을 사용합니다. 두 번째 인수를 사용하면 wait-target 개체를 미리 설정합니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # Target는 dye를 더블클릭하기 전에 배치됩니다.

    # Target는 dye를 더블클릭하기 전에 배치됩니다.
    VAR dye = UO.LastObject()
    VAR target = UO.LastTarget()
    IF UO.Exists(dye) AND UO.Exists(target) THEN
        UO.Dye(dye,target)
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- Target는 dye를 더블클릭하기 전에 배치됩니다.

### 저장된 이름

```vb
# 저장된 이름
#
# 전송된 컬러링 아이템을 사용합니다. 두 번째 인수를 사용하면 wait-target 개체를 미리 설정합니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # 이 예에서는 이전에 저장된 이름 dye 및 cloth를 사용합니다.

    # 이 예에서는 이전에 저장된 이름 dye 및 cloth를 사용합니다.
    IF UO.Exists('dye') AND UO.Exists('cloth') THEN
        UO.Dye('dye','cloth')
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 이 예에서는 이전에 저장된 이름 dye 및 cloth를 사용합니다.

---

[ru](API-UO-Dye) · [en](API-UO-Dye-en) · [uk](API-UO-Dye-uk) · [de](API-UO-Dye-de) · [fr](API-UO-Dye-fr) · [it](API-UO-Dye-it) · [es](API-UO-Dye-es) · [zh-tw](API-UO-Dye-zh-tw) · [ja](API-UO-Dye-ja) · [ko](API-UO-Dye-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
