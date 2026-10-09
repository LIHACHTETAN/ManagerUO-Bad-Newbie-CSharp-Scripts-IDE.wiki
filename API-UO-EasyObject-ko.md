# UO.EasyObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

대화형 쿼리 target 없이 개체 이름을 저장합니다.

## 정확한 구문

```text
UO.EasyObject(name:Any) -> Unit
UO.EasyObject(name:Any, object:Any) -> Unit
```

## 매개변수

- `name` — 레코드 이름은 runtime Objects이며 이는 String로 변환됩니다.
- `object` — 선택적 serial/링크. 이것이 없으면 GetLastObject가 저장됩니다.

## 반환값

Unit - 반환 값이 없습니다.

## 동작

- State.Objects.Set는 이름 항목을 대체합니다. 단일 인수 형식은 LastTarget 대신 마지막으로 사용된 개체를 사용합니다. 이 분기에서는 세계에 객체가 있는지 별도로 확인하지 않습니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ExecuteLegacyManualAlias

대화형 쿼리 target 없이 개체 이름을 저장합니다. 이 단계에서는 `GetLastObject`가 호출됩니다. `Objects`의 상태를 읽거나 변경합니다. State.Objects.Set는 이름 항목을 대체합니다. 단일 인수 형식은 LastTarget 대신 마지막으로 사용된 개체를 사용합니다. 이 분기에서는 세계에 객체가 있는지 별도로 확인하지 않습니다.

```csharp
case "easyobject":
                    if (arguments.Length > 1) state.Objects.Set(Text(0), Arg(1));
                    else if (arguments.Length > 0) state.Objects.Set(Text(0), bridge.GetLastObject());
                    break;
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteLegacyManualAlias`.

#### 2. GetLastObject

`GetLastObject` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public int GetLastObject() => Invoke(() => (int)_world.LastObject);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetLastObject`.

외부 명령의 결과: Unit - 반환 값이 없습니다.


## 예제

### 마지막 개체 저장

```vb
# 마지막 개체 저장
#
# 대화형 쿼리 target 없이 개체 이름을 저장합니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # 이름은 현재 LastObject에 부여됩니다.

    # 이름은 현재 LastObject에 부여됩니다.
    UO.EasyObject('last-used')
END SUB
```

**매개변수 및 실행 설명:**

- 이름은 현재 LastObject에 부여됩니다.

### 자신을 구하세요

```vb
# 자신을 구하세요
#
# 대화형 쿼리 target 없이 개체 이름을 저장합니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # 두 개의 인수 형식은 전달된 serial를 유지합니다.

    # 두 개의 인수 형식은 전달된 serial를 유지합니다.
    UO.EasyObject('me',UO.Self())
END SUB
```

**매개변수 및 실행 설명:**

- 두 개의 인수 형식은 전달된 serial를 유지합니다.

### 임시 항목 삭제

```vb
# 임시 항목 삭제
#
# 대화형 쿼리 target 없이 개체 이름을 저장합니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # Forget는 저장된 이름 연결만 삭제합니다.

    # Forget는 저장된 이름 연결만 삭제합니다.
    UO.EasyObject('temporary',UO.Self())
    UO.Forget('temporary')
END SUB
```

**매개변수 및 실행 설명:**

- Forget는 저장된 이름 연결만 삭제합니다.

---

[ru](API-UO-EasyObject) · [en](API-UO-EasyObject-en) · [uk](API-UO-EasyObject-uk) · [de](API-UO-EasyObject-de) · [fr](API-UO-EasyObject-fr) · [it](API-UO-EasyObject-it) · [es](API-UO-EasyObject-es) · [zh-tw](API-UO-EasyObject-zh-tw) · [ja](API-UO-EasyObject-ja) · [ko](API-UO-EasyObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
