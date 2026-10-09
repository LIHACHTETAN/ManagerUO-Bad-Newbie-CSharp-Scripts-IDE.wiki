# UO.GetBuffBarInfo

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

현재 문자의 스냅샷 buff icons를 반환합니다.

## 정확한 구문

```text
UO.GetBuffBarInfo() -> Any
```

## 매개변수

매개변수가 없습니다.

## 반환값

type|graphic|remainingMilliseconds|text 형식의 Array 줄입니다. Timer=uint.MaxValue의 경우 remainingMilliseconds=-1; 그렇지 않으면 max(0,Timer-Time.Ticks). 문자/아이콘 없음 - 빈 배열입니다.

## 동작

- 데이터는 서버에 대한 요청 없이 Player.BuffIcons.Values에서 가져옵니다. remainingMilliseconds 값은 클라이언트 타이머를 참조하며 최신이 아닐 수 있습니다. -1는 오류가 아닌 무기한 타이머를 나타냅니다. Text는 |를 포함할 수 있습니다. 문자이므로 정확히 4개의 주요 단어가 있을 것으로 예상되지는 않습니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ExecuteClientApiCompatibility

현재 문자의 스냅샷 buff icons를 반환합니다. 이 단계에서는 `GetBuffBarInfo`가 호출됩니다. 데이터는 서버에 대한 요청 없이 Player.BuffIcons.Values에서 가져옵니다. remainingMilliseconds 값은 클라이언트 타이머를 참조하며 최신이 아닐 수 있습니다. -1는 오류가 아닌 무기한 타이머를 나타냅니다. Text는 |를 포함할 수 있습니다. 문자이므로 정확히 4개의 주요 단어가 있을 것으로 예상되지는 않습니다.

```csharp
case "getbuffbarinfo": return StringArray(bridge.GetBuffBarInfo());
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

#### 4. GetBuffBarInfo

`GetBuffBarInfo` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public string[] GetBuffBarInfo() => Invoke(() => _world.Player?.BuffIcons.Values
            .Select(buff => string.Join("|",
                (int)buff.Type,
                buff.Graphic,
                buff.Timer == uint.MaxValue ? -1 : Math.Max(0L, buff.Timer - Time.Ticks),
                buff.Text ?? string.Empty))
            .ToArray() ?? Array.Empty<string>());
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetBuffBarInfo`.

외부 명령의 결과: type|graphic|remainingMilliseconds|text 형식의 Array 행. Timer=uint.MaxValue의 경우 remainingMilliseconds=-1; 그렇지 않으면 max(0,Timer-Time.Ticks). 문자/아이콘 없음 - 빈 배열입니다.


## 예제

### 디스플레이 스냅샷 buff bar

```vb
# 디스플레이 스냅샷 buff bar
#
# 현재 문자의 스냅샷 buff icons를 반환합니다.
#
# type|graphic|remainingMilliseconds|text 형식의 Array 줄입니다. Timer=uint.MaxValue의 경우
# remainingMilliseconds=-1; 그렇지 않으면 max(0,Timer-Time.Ticks). 문자/아이콘 없음 - 빈 배열입니다.

SUB Main()
    # 각 줄에는 type, graphic, 나머지 타이머 및 텍스트가 포함됩니다.

    # 각 줄에는 type, graphic, 나머지 타이머 및 텍스트가 포함됩니다.
    VAR buffs = UO.GetBuffBarInfo()
    FOR i = 0 TO GetArrayLength(buffs)-1
        UO.Print(buffs[i])
    NEXT
END SUB
```

**매개변수 및 실행 설명:**

- 각 줄에는 type, graphic, 나머지 타이머 및 텍스트가 포함됩니다.

### 알려진 buffs의 수

```vb
# 알려진 buffs의 수
#
# 현재 문자의 스냅샷 buff icons를 반환합니다.
#
# type|graphic|remainingMilliseconds|text 형식의 Array 줄입니다. Timer=uint.MaxValue의 경우
# remainingMilliseconds=-1; 그렇지 않으면 max(0,Timer-Time.Ticks). 문자/아이콘 없음 - 빈 배열입니다.

SUB Main()
    # 크기는 현재 클라이언트 아이콘을 반영합니다.

    # 크기는 현재 클라이언트 아이콘을 반영합니다.
    VAR buffs = UO.GetBuffBarInfo()
    UO.Print(STR(GetArrayLength(buffs)))
END SUB
```

**매개변수 및 실행 설명:**

- 크기는 현재 클라이언트 아이콘을 반영합니다.

### 휴식 후 신선한 샷

```vb
# 휴식 후 신선한 샷
#
# 현재 문자의 스냅샷 buff icons를 반환합니다.
#
# type|graphic|remainingMilliseconds|text 형식의 Array 줄입니다. Timer=uint.MaxValue의 경우
# remainingMilliseconds=-1; 그렇지 않으면 max(0,Timer-Time.Ticks). 문자/아이콘 없음 - 빈 배열입니다.

SUB Main()
    # 새로운 호출은 현재 세트를 다시 읽습니다. 이전 어레이는 스냅샷으로 남아 있습니다.

    # 새로운 호출은 현재 세트를 다시 읽습니다. 이전 어레이는 스냅샷으로 남아 있습니다.
    VAR before = UO.GetBuffBarInfo()
    WAIT(1000)
    VAR after = UO.GetBuffBarInfo()
    UO.Print(STR(GetArrayLength(before))+' '+STR(GetArrayLength(after)))
END SUB
```

**매개변수 및 실행 설명:**

- 새로운 호출은 현재 세트를 다시 읽습니다. 이전 어레이는 스냅샷으로 남아 있습니다.

---

[ru](API-UO-GetBuffBarInfo) · [en](API-UO-GetBuffBarInfo-en) · [uk](API-UO-GetBuffBarInfo-uk) · [de](API-UO-GetBuffBarInfo-de) · [fr](API-UO-GetBuffBarInfo-fr) · [it](API-UO-GetBuffBarInfo-it) · [es](API-UO-GetBuffBarInfo-es) · [zh-tw](API-UO-GetBuffBarInfo-zh-tw) · [ja](API-UO-GetBuffBarInfo-ja) · [ko](API-UO-GetBuffBarInfo-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
