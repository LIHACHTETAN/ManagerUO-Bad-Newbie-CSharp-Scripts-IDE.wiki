# UO.ClickOnObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

GameActions.SingleClick를 통해 개체에 대한 단일 클릭을 보냅니다.

## 정확한 구문

```text
UO.ClickOnObject(ObjID:Any) -> Unit
```

## 매개변수

- `ObjID` — Serial 개체 또는 지원되는 이름 self/backpack/lasttarget/저장된 개체; 숫자 문자열과 0x 문자열은 runtime에서 허용됩니다.

## 반환값

Unit - 반환 값이 없습니다.

## 동작

- Click는 ObjectChecked를 통해 링크를 확인합니다. ClickOnObject는 먼저 serial에 대해 Arg를 사용하고 Click(int)를 호출합니다. 이는 DoubleClick나 아이템 사용이 아닌 아이템의 서명/정보에 대한 요청입니다. 서버 응답은 비동기적으로 제공됩니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ExecuteClientApiCompatibility

GameActions.SingleClick를 통해 개체에 대한 단일 클릭을 보냅니다. Click는 ObjectChecked를 통해 링크를 확인합니다. ClickOnObject는 먼저 serial에 대해 Arg를 사용하고 Click(int)를 호출합니다. 이는 DoubleClick나 아이템 사용이 아닌 아이템의 서명/정보에 대한 요청입니다. 서버 응답은 비동기적으로 제공됩니다.

```csharp
case "clickonobject": Click(Arg(0)); return InjectionValue.Unit;
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. Click

`Click` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public void Click(InjectionValue name) => ObjectChecked(name, id => Click(id));
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `Click`.

#### 3. Click

`Click` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. 이 단계에서는 `Click`가 호출됩니다.

```csharp
public void Click(int id) => bridge.Click(id);
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `Click`.

#### 4. Click

`Click` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public void Click(int id) => Invoke(() => GameActions.SingleClick(_world, (uint)id));
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `Click`.

외부 명령의 결과: Unit - 반환 값이 없습니다.


## 예제

### 캐릭터를 클릭하세요

```vb
# 캐릭터를 클릭하세요
#
# GameActions.SingleClick를 통해 개체에 대한 단일 클릭을 보냅니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # 한 번의 클릭이 self로 전송됩니다.

    # 한 번의 클릭이 self로 전송됩니다.
    UO.ClickOnObject('self')
END SUB
```

**매개변수 및 실행 설명:**

- 한 번의 클릭이 self로 전송됩니다.

### 마지막 목표를 클릭하세요

```vb
# 마지막 목표를 클릭하세요
#
# GameActions.SingleClick를 통해 개체에 대한 단일 클릭을 보냅니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # 전송하기 전에 대상의 로컬 존재 여부를 확인합니다.

    # 전송하기 전에 대상의 로컬 존재 여부를 확인합니다.
    VAR target = UO.LastTarget()
    IF UO.Exists(target) THEN
        UO.ClickOnObject(target)
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 전송하기 전에 대상의 로컬 존재 여부를 확인합니다.

### 배낭을 클릭하세요

```vb
# 배낭을 클릭하세요
#
# GameActions.SingleClick를 통해 개체에 대한 단일 클릭을 보냅니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # 배낭을 한 번 클릭하면 두 번 클릭하는 것처럼 열리지 않습니다.

    # 배낭을 한 번 클릭하면 두 번 클릭하는 것처럼 열리지 않습니다.
    VAR bag = UO.Backpack()
    IF bag <> 0 THEN
        UO.ClickOnObject(bag)
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 배낭을 한 번 클릭하면 두 번 클릭하는 것처럼 열리지 않습니다.

---

[ru](API-UO-ClickOnObject) · [en](API-UO-ClickOnObject-en) · [uk](API-UO-ClickOnObject-uk) · [de](API-UO-ClickOnObject-de) · [fr](API-UO-ClickOnObject-fr) · [it](API-UO-ClickOnObject-it) · [es](API-UO-ClickOnObject-es) · [zh-tw](API-UO-ClickOnObject-zh-tw) · [ja](API-UO-ClickOnObject-ja) · [ko](API-UO-ClickOnObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
