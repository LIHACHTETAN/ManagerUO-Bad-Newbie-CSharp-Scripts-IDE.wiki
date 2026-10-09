# UO.GetContextMenu

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

현재 상황에 맞는 메뉴 모델의 항목 문자열을 읽습니다.

## 정확한 구문

```text
UO.GetContextMenu() -> Any
```

## 매개변수

매개변수가 없습니다.

## 반환값

ServerMenus.Context.GetYokoItems()의 Array 행; 모델이 없으면 빈 배열입니다.

## 동작

- RequestContextMenu를 보내지 않으며 서버 응답을 기다리지 않습니다. 새로운 메뉴를 얻으려면 먼저 별도로 요청한 후 해당 모델이 나타날 때까지 기다리세요. ClearContextMenu는 읽은 후 모델을 삭제합니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ExecuteClientApiCompatibility

현재 상황에 맞는 메뉴 모델의 항목 문자열을 읽습니다. 이 단계에서는 `GetContextMenu`가 호출됩니다. RequestContextMenu를 보내지 않으며 서버 응답을 기다리지 않습니다. 새로운 메뉴를 얻으려면 먼저 별도로 요청한 후 해당 모델이 나타날 때까지 기다리세요. ClearContextMenu는 읽은 후 모델을 삭제합니다.

```csharp
case "getcontextmenu": return StringArray(bridge.GetContextMenu());
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. StringArray

`StringArray` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
private static InjectionValue StringArray(IEnumerable<string> values)
            => new InjectionValue((values ?? Array.Empty<string>()).Select(value => new InjectionValue(value)).ToArray());
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `StringArray`.

#### 3. StringArray

`StringArray` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
return StringArray(lines);
        }


        private int GetJournalStartAge(InjectionValue value)
        {
            double raw = value.Kind == InjectionValueKind.Decimal ? value.Decimal : NumberConversions.ToInt(value);
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `StringArray`.

#### 4. GetContextMenu

`GetContextMenu` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public string[] GetContextMenu() => Invoke(() => _world.ServerMenus.Context?.GetYokoItems() ?? Array.Empty<string>());
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetContextMenu`.

#### 5. GetYokoItems

`GetYokoItems` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
internal string[] GetYokoItems() => Items.Select(i => i.Name).ToArray();
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/SessionMenus.cs`; 기능 `GetYokoItems`.

#### 6. GetYokoItems

`GetYokoItems` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
internal string[] GetYokoItems() => IsDisposed ? Array.Empty<string>() : _data.Items.Select(item =>
        $"0x{item.Index:X4}|0x{item.Cliloc:X8}|{Client.UO.FileManager.Clilocs.GetString(item.Cliloc)}|0x{item.Flags:X4}|0x{item.Hue:X4}").ToArray();
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/SessionMenus.cs`; 기능 `GetYokoItems`.

외부 명령의 결과: ServerMenus.Context.GetYokoItems()의 Array 행; 모델이 없으면 빈 배열입니다.


## 예제

### 현재 메뉴 읽기

```vb
# 현재 메뉴 읽기
#
# 현재 상황에 맞는 메뉴 모델의 항목 문자열을 읽습니다.
#
# ServerMenus.Context.GetYokoItems()의 Array 행; 모델이 없으면 빈 배열입니다.

SUB Main()
    # 기존 모델을 읽습니다.

    # 기존 모델을 읽습니다.
    VAR entries = UO.GetContextMenu()
    FOR i = 0 TO GetArrayLength(entries)-1
        UO.Print(entries[i])
    NEXT
END SUB
```

**매개변수 및 실행 설명:**

- 기존 모델을 읽습니다.

### 요청하고 나중에 읽으세요

```vb
# 요청하고 나중에 읽으세요
#
# 현재 상황에 맞는 메뉴 모델의 항목 문자열을 읽습니다.
#
# ServerMenus.Context.GetYokoItems()의 Array 행; 모델이 없으면 빈 배열입니다.

SUB Main()
    # 500 ms - 서버 응답을 보장하지 않는 일시 중지 예입니다. 빈 배열이 허용됩니다.

    # 500 ms - 서버 응답을 보장하지 않는 일시 중지 예입니다. 빈 배열이 허용됩니다.
    UO.RequestContextMenu(UO.Self())
    WAIT(500)
    VAR entries = UO.GetContextMenu()
    UO.Print(STR(GetArrayLength(entries)))
END SUB
```

**매개변수 및 실행 설명:**

- 500 ms - 서버 응답을 보장하지 않는 일시 중지 예입니다. 빈 배열이 허용됩니다.

### 청소 전 사진

```vb
# 청소 전 사진
#
# 현재 상황에 맞는 메뉴 모델의 항목 문자열을 읽습니다.
#
# ServerMenus.Context.GetYokoItems()의 Array 행; 모델이 없으면 빈 배열입니다.

SUB Main()
    # 메뉴 모델을 지워도 저장된 배열은 사라지지 않습니다.

    # 메뉴 모델을 지워도 저장된 배열은 사라지지 않습니다.
    VAR entries = UO.GetContextMenu()
    UO.ClearContextMenu()
    UO.Print(STR(GetArrayLength(entries)))
END SUB
```

**매개변수 및 실행 설명:**

- 메뉴 모델을 지워도 저장된 배열은 사라지지 않습니다.

---

[ru](API-UO-GetContextMenu) · [en](API-UO-GetContextMenu-en) · [uk](API-UO-GetContextMenu-uk) · [de](API-UO-GetContextMenu-de) · [fr](API-UO-GetContextMenu-fr) · [it](API-UO-GetContextMenu-it) · [es](API-UO-GetContextMenu-es) · [zh-tw](API-UO-GetContextMenu-zh-tw) · [ja](API-UO-GetContextMenu-ja) · [ko](API-UO-GetContextMenu-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
