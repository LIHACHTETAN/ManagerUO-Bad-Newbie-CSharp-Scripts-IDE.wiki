# UO.GetMenuItems

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

이미 열려 있는 기존 서버 메뉴의 항목을 읽습니다.

## 정확한 구문

```text
UO.GetMenuItems(Caption:Any) -> Any
```

## 매개변수

- `Caption` — 이전 서버 메뉴 제목의 하위 문자열입니다. OrdinalIgnoreCase를 검색하세요. 빈 줄은 모든 헤더와 일치합니다.

## 반환값

Array 라인. 품목 이름/설명 줄 GetYokoItems. 적합한 메뉴가 없으면 빈 배열이 생성됩니다.

## 동작

- 제목 부분 문자열과 일치하는 Disposed가 아닌 마지막 메뉴가 선택됩니다. 이 명령은 메뉴를 열지 않고 hook를 넣지 않으며 항목을 선택하지 않습니다. 이것은 컨텍스트 메뉴가 아니며 일반 서버 gump가 아닙니다.
- 순서는 모델의 포인트에 해당합니다. 목록은 스냅샷입니다. 후속 메뉴 변경은 저장된 배열을 업데이트하지 않습니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ExecuteClientApiCompatibility

이미 열려 있는 기존 서버 메뉴의 항목을 읽습니다. 이 단계에서는 `GetMenuItems`가 호출됩니다. 제목 부분 문자열과 일치하는 Disposed가 아닌 마지막 메뉴가 선택됩니다. 이 명령은 메뉴를 열지 않고 hook를 넣지 않으며 항목을 선택하지 않습니다. 이것은 컨텍스트 메뉴도 아니고 일반 서버 gump도 아닙니다. 순서는 모델의 포인트에 해당합니다. 목록은 스냅샷입니다. 후속 메뉴 변경은 저장된 배열을 업데이트하지 않습니다.

```csharp
case "getmenuitems": return StringArray(bridge.GetMenuItems(Text(0), false));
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

#### 4. GetMenuItems

`GetMenuItems` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public string[] GetMenuItems(string caption, bool extended) => Invoke(() =>
        {
            SessionMenu menu = _world.ServerMenus.Snapshot().LastOrDefault(value => !value.IsDisposed
                && value.YokoCaption.IndexOf(caption ?? string.Empty, StringComparison.OrdinalIgnoreCase) >= 0);
            return menu == null ? Array.Empty<string>() : extended ? menu.GetYokoItemsEx() : menu.GetYokoItems();
        });
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetMenuItems`.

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

외부 명령의 결과: Array 라인. 품목 이름/설명 줄 GetYokoItems. 적합한 메뉴가 없으면 빈 배열이 생성됩니다.


## 예제

### 모든 항목 표시

```vb
# 모든 항목 표시
#
# 이미 열려 있는 기존 서버 메뉴의 항목을 읽습니다.
#
# Array 라인. 품목 이름/설명 줄 GetYokoItems. 적합한 메뉴가 없으면 빈 배열이 생성됩니다.

SUB Main()
    # 빈 배열은 루프로부터 안전합니다.

    # 빈 배열은 루프로부터 안전합니다.
    VAR items = UO.GetMenuItems('')
    FOR i = 0 TO GetArrayLength(items)-1
        UO.Print(items[i])
    NEXT
END SUB
```

**매개변수 및 실행 설명:**

- 빈 배열은 루프로부터 안전합니다.

### 첫 번째 포인트

```vb
# 첫 번째 포인트
#
# 이미 열려 있는 기존 서버 메뉴의 항목을 읽습니다.
#
# Array 라인. 품목 이름/설명 줄 GetYokoItems. 적합한 메뉴가 없으면 빈 배열이 생성됩니다.

SUB Main()
    # 인덱스 0는 크기를 확인한 후에만 읽습니다.

    # 인덱스 0는 크기를 확인한 후에만 읽습니다.
    VAR items = UO.GetMenuItems('')
    IF GetArrayLength(items) > 0 THEN
        UO.Print(items[0])
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 인덱스 0는 크기를 확인한 후에만 읽습니다.

### 닫기 전 스냅샷 저장

```vb
# 닫기 전 스냅샷 저장
#
# 이미 열려 있는 기존 서버 메뉴의 항목을 읽습니다.
#
# Array 라인. 품목 이름/설명 줄 GetYokoItems. 적합한 메뉴가 없으면 빈 배열이 생성됩니다.

SUB Main()
    # 서버 메뉴를 취소한 후에도 어레이는 계속 사용 가능합니다.

    # 서버 메뉴를 취소한 후에도 어레이는 계속 사용 가능합니다.
    VAR items = UO.GetMenuItems('')
    UO.CloseMenu()
    UO.Print(STR(GetArrayLength(items)))
END SUB
```

**매개변수 및 실행 설명:**

- 서버 메뉴를 취소한 후에도 어레이는 계속 사용 가능합니다.

---

[ru](API-UO-GetMenuItems) · [en](API-UO-GetMenuItems-en) · [uk](API-UO-GetMenuItems-uk) · [de](API-UO-GetMenuItems-de) · [fr](API-UO-GetMenuItems-fr) · [it](API-UO-GetMenuItems-it) · [es](API-UO-GetMenuItems-es) · [zh-tw](API-UO-GetMenuItems-zh-tw) · [ja](API-UO-GetMenuItems-ja) · [ko](API-UO-GetMenuItems-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
