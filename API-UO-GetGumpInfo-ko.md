# UO.GetGumpInfo

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

서버 검프와 해당 컨트롤의 일관된 스냅샷을 읽습니다.

## 정확한 구문

```text
UO.GetGumpInfo(GumpIndex:Any) -> Array
```

## 매개변수

- `GumpIndex` — 필수 Integer: 0부터 GetGumpsCount()-1까지의 인덱스입니다. serial이나 GumpID가 아닙니다. 음수와 범위 밖 인덱스는 유효하지 않습니다. 창을 열거나 닫거나 순서를 바꾸면 인덱스가 달라집니다.

## 반환값

Array — 5개 필드의 Array: [0] Integer serial, [1] Integer GumpID, [2] 공백만 있는 문자열을 제외한 텍스트 Array<String>, [3] 일반 버튼 설명 Array<String>, [4] 중첩된 항목을 포함한 모든 유효 컨트롤 설명 Array<String>. 잘못되거나 닫혔거나 무시된 검프는 []를 반환합니다. 최상위 비트가 설정된 ID는 음수 Integer입니다. Hex로 비트 표현을 표시합니다.

## 동작

- 게임 스레드에 한 번 요청하여 전체 스냅샷을 복사합니다. 이후 변경하거나 창을 닫아도 저장된 배열은 변하지 않습니다. 활성 서버 검프만 포함하며 로컬 배낭, 지도, 설정 창은 제외합니다.
- 이 BASIC 배열은 Pascal TGumpInfo 레코드나 원본 레이아웃 패킷이 아닙니다. 설명에는 종류, page, ID, X/Y, 크기가 포함됩니다. 버튼에는 ButtonID, action, toPage와 이미지가, 선택 요소에는 checked와 inactive/active가 추가됩니다. 텍스트에는 공백과 =가 포함될 수 있습니다. 라디오 버튼은 [4]에 속하며 [3]에는 없습니다.
- AddGumpIgnoreByID/BySerial은 현재 스크립트에서 이 읽기 결과를 숨기고 ClearGumpsIgnore는 필터를 해제합니다. GetGumpsCount는 변하지 않습니다. 검프가 존재해도 텍스트 배열은 비어 있을 수 있습니다. 배열 길이는 Len이 아닌 GetArrayLength로 읽습니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ExecuteClientApiCompatibility

단일 서버 Gump의 식별자 및 요소에 대한 일관된 스냅샷을 반환합니다. 이 단계에서는 `GetGumpId`, `GetGumpSerial`, `GetGumpTextLines`, `GetGumpButtonsDescription`, `GetGumpFullLines`가 호출됩니다. `IgnoredGumpIds`, `IgnoredGumpSerials`의 상태를 읽거나 변경합니다. 활성 서버 검프와 함께 작동합니다. 배낭, 지도, 설정 및 기타 로컬 창은 이 목록에 포함되지 않습니다. 한 번의 호출은 게임 스레드의 데이터를 읽습니다. 통화마다 목록의 상태가 다를 수 있습니다. 전체 스냅샷은 하나의 게임 스레드 요청으로 복사됩니다. 반환 후 창을 변경/닫아도 저장된 배열은 변경되지 않습니다. Pascal TGumpInfo가 아닌 BASIC API 프로젝트 형식입니다. Pascal 명명된 필드는 지원되지 않습니다. 요소는 원래 마크업 패키지가 아닌 현재 컨트롤을 설명하는 문자열로 표시됩니다. 컨트롤 설명은 유형, 페이지, ID, X/Y, 치수를 나타냅니다. 버튼에는 ButtonID, action, toPage 및 graphic가 추가로 포함되어 있습니다. 스위치 - ID, checked, inactive/active. 텍스트에는 공백과 =가 포함될 수 있습니다. 문자열은 무조건 공백으로 구문 분석할 수 없습니다. AddGumpIgnoreByID/AddGumpIgnoreBySerial 현재 스크립트에서 이 읽기 결과만 숨깁니다. ClearGumpsIgnore는 이러한 필터를 제거합니다. GetGumpsCount는 감소하지 않습니다.

```csharp
case "getgumpinfo":
                {
                    int index = Arg(0);
                    GumpSnapshot snapshot;
                    if (bridge is IApiGumpAccess reader)
                        snapshot = reader.ReadGump(index);
                    else
                    {
                        int id = bridge.GetGumpId(index);
                        snapshot = id == 0 ? null : new GumpSnapshot(bridge.GetGumpSerial(index), id,
                            bridge.GetGumpTextLines(index), bridge.GetGumpButtonsDescription(index), bridge.GetGumpFullLines(index));
                    }
                    if (snapshot == null || state.IgnoredGumpIds.Contains(snapshot.Id)
                        || state.IgnoredGumpSerials.Contains(snapshot.Serial))
                        return new InjectionValue(Array.Empty<InjectionValue>());
                    return new InjectionValue(new[]
                    {
                        new InjectionValue(snapshot.Serial), new InjectionValue(snapshot.Id), StringArray(snapshot.Text),
                        StringArray(snapshot.Buttons), StringArray(snapshot.Controls)
                    });
                }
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

#### 4. GetGumpId

`GetGumpId` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public int GetGumpId(int index) => Invoke(() => (int)(ServerGumpsUnsafe().ElementAtOrDefault(index)?.ServerSerial ?? 0));
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetGumpId`.

#### 5. GetGumpSerial

`GetGumpSerial` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public int GetGumpSerial(int index) => Invoke(() => (int)(ServerGumpsUnsafe().ElementAtOrDefault(index)?.LocalSerial ?? 0));
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetGumpSerial`.

#### 6. GetGumpTextLines

`GetGumpTextLines` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public string[] GetGumpTextLines(int index) => Invoke(() =>
        {
            Gump gump = ServerGumpsUnsafe().ElementAtOrDefault(index);
            return gump == null ? Array.Empty<string>() : Descendants(gump).Select(GetControlText).Where(text => !string.IsNullOrWhiteSpace(text)).ToArray();
        });
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetGumpTextLines`.

#### 7. GetGumpButtonsDescription

`GetGumpButtonsDescription` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public string[] GetGumpButtonsDescription(int index) => Invoke(() =>
        {
            Gump gump = ServerGumpsUnsafe().ElementAtOrDefault(index);
            return gump == null ? Array.Empty<string>() : Descendants(gump)
                .Where(IsButtonControl).Select(DescribeControl).ToArray();
        });
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetGumpButtonsDescription`.

#### 8. GetGumpFullLines

`GetGumpFullLines` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public string[] GetGumpFullLines(int index) => Invoke(() =>
        {
            Gump gump = ServerGumpsUnsafe().ElementAtOrDefault(index);
            return gump == null ? Array.Empty<string>() : Descendants(gump).Select(DescribeControl).ToArray();
        });
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetGumpFullLines`.

외부 명령의 결과: Array - 정확히 5개의 요소: [0] Integer serial; [1] Integer GumpID; [2] Array<String> 비어 있지 않은 텍스트; [3] Array<String> 일반 버튼 설명; [4] Array<String> 중첩된 요소를 포함하여 모든 살아있는 요소에 대한 설명입니다. 이 스크립트에 의해 유효하지 않거나 닫히거나 무시된 검프는 빈 배열 []을 생성합니다. 최상위 비트가 있는 ID는 음수 Integer로 표시됩니다. 빈 텍스트 배열 자체가 창이 없다는 의미는 아닙니다.


## 예제

### 두 ID 읽기

```vb
# 두 ID 읽기
#
# 서버 검프와 해당 컨트롤의 일관된 스냅샷을 읽습니다.
#
# Array — 5개 필드의 Array: [0] Integer serial, [1] Integer GumpID, [2] 공백만 있는 문자열을 제외한 텍스트
# Array<String>, [3] 일반 버튼 설명 Array<String>, [4] 중첩된 항목을 포함한 모든 유효 컨트롤 설명 Array<String>. 잘못되거나
# 닫혔거나 무시된 검프는 []를 반환합니다. 최상위 비트가 설정된 ID는 음수 Integer입니다. Hex로 비트 표현을 표시합니다.

SUB Main()
    # 0은 첫 번째 서버 검프입니다. 필드에 접근하기 전에 GetArrayLength(info)=5인지 확인합니다. info[0]은 serial이고 info[1]은 같은
    # 스냅샷의 GumpID입니다.

    VAR info = UO.GetGumpInfo(0)
    IF GetArrayLength(info) = 5 THEN
        UO.Print('Serial=' + Hex(info[0]))
        UO.Print('GumpID=' + Hex(info[1]))
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 0은 첫 번째 서버 검프입니다. 필드에 접근하기 전에 GetArrayLength(info)=5인지 확인합니다. info[0]은 serial이고 info[1]은 같은 스냅샷의 GumpID입니다.

### 실제 ButtonID 나열하기

```vb
# 실제 ButtonID 나열하기
#
# 서버 검프와 해당 컨트롤의 일관된 스냅샷을 읽습니다.
#
# Array — 5개 필드의 Array: [0] Integer serial, [1] Integer GumpID, [2] 공백만 있는 문자열을 제외한 텍스트
# Array<String>, [3] 일반 버튼 설명 Array<String>, [4] 중첩된 항목을 포함한 모든 유효 컨트롤 설명 Array<String>. 잘못되거나
# 닫혔거나 무시된 검프는 []를 반환합니다. 최상위 비트가 설정된 ID는 음수 Integer입니다. Hex로 비트 표현을 표시합니다.

SUB Main()
    # info[3]은 버튼 설명을 담습니다. i는 줄 인덱스이며 응답에 사용할 ID는 설명의 ButtonID 필드에 있습니다. 라디오 버튼은 전체 컨트롤 목록에 포함됩니다.

    VAR info = UO.GetGumpInfo(0)
    IF GetArrayLength(info) = 5 THEN
        VAR buttons = info[3]
        VAR i = 0
        WHILE i < GetArrayLength(buttons)
            UO.Print(buttons[i])
            i = i + 1
        WEND
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- info[3]은 버튼 설명을 담습니다. i는 줄 인덱스이며 응답에 사용할 ID는 설명의 ButtonID 필드에 있습니다. 라디오 버튼은 전체 컨트롤 목록에 포함됩니다.

### 닫기 전에 텍스트 보관하기

```vb
# 닫기 전에 텍스트 보관하기
#
# 서버 검프와 해당 컨트롤의 일관된 스냅샷을 읽습니다.
#
# Array — 5개 필드의 Array: [0] Integer serial, [1] Integer GumpID, [2] 공백만 있는 문자열을 제외한 텍스트
# Array<String>, [3] 일반 버튼 설명 Array<String>, [4] 중첩된 항목을 포함한 모든 유효 컨트롤 설명 Array<String>. 잘못되거나
# 닫혔거나 무시된 검프는 []를 반환합니다. 최상위 비트가 설정된 ID는 음수 Integer입니다. Hex로 비트 표현을 표시합니다.

SUB Main()
    # info[2]는 텍스트 복사본입니다. CloseSimpleGump(0)은 NoClose가 없을 때만 로컬에서 닫으며 값을 반환하지 않습니다. 저장된 텍스트는 유지됩니다.
    # texts[0]을 읽기 전에 배열 길이를 확인합니다.

    VAR info = UO.GetGumpInfo(0)
    IF GetArrayLength(info) = 5 THEN
        VAR texts = info[2]
        UO.CloseSimpleGump(0)
        IF GetArrayLength(texts) > 0 THEN
            UO.Print(texts[0])
        END IF
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- info[2]는 텍스트 복사본입니다. CloseSimpleGump(0)은 NoClose가 없을 때만 로컬에서 닫으며 값을 반환하지 않습니다. 저장된 텍스트는 유지됩니다. texts[0]을 읽기 전에 배열 길이를 확인합니다.

---

[ru](API-UO-GetGumpInfo) · [en](API-UO-GetGumpInfo-en) · [uk](API-UO-GetGumpInfo-uk) · [de](API-UO-GetGumpInfo-de) · [fr](API-UO-GetGumpInfo-fr) · [it](API-UO-GetGumpInfo-it) · [es](API-UO-GetGumpInfo-es) · [zh-tw](API-UO-GetGumpInfo-zh-tw) · [ja](API-UO-GetGumpInfo-ja) · [ko](API-UO-GetGumpInfo-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
