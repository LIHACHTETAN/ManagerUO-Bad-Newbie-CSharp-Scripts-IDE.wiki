# UO.AddObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

나중에 스크립트에서 사용할 수 있도록 명명된 serial 개체를 저장합니다. 두 개의 인수 형식은 개체를 즉시 지정합니다. 단일 인수는 커서로 객체를 선택하도록 트리거합니다.

## 정확한 구문

```text
UO.AddObject(name:Any, objectRawId:Any) -> Unit
UO.AddObject(name:String) -> Unit
```

## 매개변수

- `name` — runtime에서 객체를 사용할 수 있는 비어 있지 않은 이름입니다.
- `objectRawId` — serial 또는 이미 저장된 개체 이름입니다. 단일 인수 오버로드는 이 매개 변수를 허용하지 않지만 대신 개체 선택을 요청합니다.

## 반환값

`Unit`. 이름별로 객체를 읽어 저장된 바인딩을 확인하세요. 호출은 serial를 반환하지 않습니다.

## 동작

- 두 개의 인수가 주어지면 runtime는 `objectRawId`를 확인하고 serial를 `name` 아래에 저장합니다. 하나의 인수를 사용하여 클라이언트는 객체 선택을 요청합니다. 즉, 항목 또는 mobile가 선택되지만 맵 셀은 선택되지 않습니다. 선택하기 전에 동일한 이름의 이전 바인딩이 삭제됩니다. 커서를 취소하거나 잃어도 커서가 복원되지 않습니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. AddObject

나중에 스크립트에서 사용할 수 있도록 명명된 serial 개체를 저장합니다. 두 개의 인수 형식은 개체를 즉시 지정합니다. 단일 인수는 커서로 객체를 선택하도록 트리거합니다. 두 개의 인수가 주어지면 runtime는 `objectRawId`를 확인하고 serial를 `name` 아래에 저장합니다. 하나의 인수를 사용하여 클라이언트는 객체 선택을 요청합니다. 즉, 항목 또는 mobile가 선택되지만 맵 셀은 선택되지 않습니다. 선택하기 전에 동일한 이름의 이전 바인딩이 삭제됩니다. 커서를 취소하거나 잃어도 커서가 복원되지 않습니다.

```csharp
public void AddObject(InjectionValue name, InjectionValue objectRawId) 
            => ObjectChecked(objectRawId, id => AddObject((string)name, id));
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `AddObject`.

#### 2. AddObject

`AddObject` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. 이 단계에서는 `Set`가 호출됩니다.

```csharp
public void AddObject(string name, int id)
            => objects.Set(name, id);
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `AddObject`.

#### 3. AddObject

`AddObject` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. 이 단계에서는 `AddObject`가 호출됩니다.

```csharp
public void AddObject(string name)
        {
            SystemMessage($"What is {name}");
            bridge.AddObject(name);
        }
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `AddObject`.

#### 4. AddObject

`AddObject` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. `Objects`의 상태를 읽거나 변경합니다.

```csharp
public void AddObject(string name)
        {
            if (string.IsNullOrWhiteSpace(name) || _runtime == null)
            {
                Error("UO.AddObject: object name is empty");
                return;
            }

            _runtime.State.Objects.Remove(name);
            GameObject result = SelectObject();
            if (result is Entity entity)
            {
                _runtime.SetObject(name, (int)entity.Serial);
                ReportStatus($"Object '{name}' = 0x{entity.Serial:X8}");
            }
            else if (result != null)
                Error("UO.AddObject: select an item or mobile, not a map tile");
        }
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `AddObject`.

외부 명령 결과: `Unit`. 이름별로 객체를 읽어 저장된 바인딩을 확인하세요. 호출은 serial를 반환하지 않습니다.


## 예제

### 알려진 항목의 serial를 편리한 이름으로 저장합니다.

```vb
# 알려진 항목의 serial를 편리한 이름으로 저장합니다.
#
# 나중에 스크립트에서 사용할 수 있도록 명명된 serial 개체를 저장합니다. 두 개의 인수 형식은 개체를 즉시 지정합니다. 단일 인수는 커서로 객체를 선택하도록
# 트리거합니다.
#
# `Unit`. 이름별로 객체를 읽어 저장된 바인딩을 확인하세요. 호출은 serial를 반환하지 않습니다.

SUB Main()
    # 알려진 항목의 serial를 편리한 이름으로 저장합니다.

    # 알려진 항목의 serial를 편리한 이름으로 저장합니다.
    UO.AddObject('supplyBox', '0x40012345')
END SUB
```

**매개변수 및 실행 설명:**

- 알려진 항목의 serial를 편리한 이름으로 저장합니다.

### 커서로 항목 또는 mobile의 선택을 요청하고 이름을 target로 지정합니다.

```vb
# 커서로 항목 또는 mobile의 선택을 요청하고 이름을 target로 지정합니다.
#
# 나중에 스크립트에서 사용할 수 있도록 명명된 serial 개체를 저장합니다. 두 개의 인수 형식은 개체를 즉시 지정합니다. 단일 인수는 커서로 객체를 선택하도록
# 트리거합니다.
#
# `Unit`. 이름별로 객체를 읽어 저장된 바인딩을 확인하세요. 호출은 serial를 반환하지 않습니다.

SUB Main()
    # 커서로 항목 또는 mobile의 선택을 요청하고 이름을 target로 지정합니다.

    # 커서로 항목 또는 mobile의 선택을 요청하고 이름을 target로 지정합니다.
    UO.AddObject('target')
END SUB
```

**매개변수 및 실행 설명:**

- 커서로 항목 또는 mobile의 선택을 요청하고 이름을 target로 지정합니다.

### 이름을 다시 저장하면 바인딩이 새 serial로 대체됩니다.

```vb
# 이름을 다시 저장하면 바인딩이 새 serial로 대체됩니다.
#
# 나중에 스크립트에서 사용할 수 있도록 명명된 serial 개체를 저장합니다. 두 개의 인수 형식은 개체를 즉시 지정합니다. 단일 인수는 커서로 객체를 선택하도록
# 트리거합니다.
#
# `Unit`. 이름별로 객체를 읽어 저장된 바인딩을 확인하세요. 호출은 serial를 반환하지 않습니다.

SUB Main()
    # 이름을 다시 저장하면 바인딩이 새 serial로 대체됩니다.

    # 이름을 다시 저장하면 바인딩이 새 serial로 대체됩니다.
    VAR selectedSerial = '0x40012345'
    UO.AddObject('supplyBox', selectedSerial)
END SUB
```

**매개변수 및 실행 설명:**

- 이름을 다시 저장하면 바인딩이 새 serial로 대체됩니다.

---

[ru](API-UO-AddObject) · [en](API-UO-AddObject-en) · [uk](API-UO-AddObject-uk) · [de](API-UO-AddObject-de) · [fr](API-UO-AddObject-fr) · [it](API-UO-AddObject-it) · [es](API-UO-AddObject-es) · [zh-tw](API-UO-AddObject-zh-tw) · [ja](API-UO-AddObject-ja) · [ko](API-UO-AddObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
