# UO.ConvertIntegerToFlags

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

숫자 마스크 tile flags를 열거형 이름 TileFlag 배열로 구문 분석합니다.

## 정확한 구문

```text
UO.ConvertIntegerToFlags(Group:Any, Value:Any) -> Any
```

## 매개변수

- `Group` — Integer: 1 또는 2만 변환을 활성화합니다. 다른 값을 사용하면 빈 배열이 생성됩니다.
- `Value` — Arg가 부호 있는 32비트 Integer로 변환된 다음 bridge가 ulong로 이어지는 마스크입니다. 높은 64 비트 플래그의 경우 이 형식은 전체 마스크를 유지하지 않습니다.

## 반환값

0이 아닌 TileFlag라는 이름을 가진 Array 문자열. 해당 비트는 마스크에 완전히 존재합니다. 마스크 0는 빈 배열을 제공합니다.

## 동작

- Group 1 및 2는 다른 디렉터리가 아닌 동일한 Enum.GetValues<TileFlag>를 사용합니다. 이는 로컬 마스크 변환입니다. tiledata 데이터는 요청되지 않습니다.
- API 등록은 Any를 사용하지만 디스패처 Arg(1)는 int를 전송합니다. ulong로 축소되면 음수 int sign-extends입니다. GetTileFlags는 또한 32의 하위 비트만 signed Integer로 반환합니다. 이 호환 쌍은 tiledata의 전체 64 비트 계약을 제공하지 않습니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ExecuteClientApiCompatibility

숫자 마스크 tile flags를 열거형 이름 TileFlag 배열로 구문 분석합니다. 이 단계에서는 `ConvertTileFlags`가 호출됩니다. Group 1 및 2는 다른 디렉터리가 아닌 동일한 Enum.GetValues<TileFlag>를 사용합니다. 이는 로컬 마스크 변환입니다. tiledata 데이터는 요청되지 않습니다. API 등록은 Any를 사용하지만 디스패처 Arg(1)는 int를 전송합니다. ulong로 축소되면 음수 int sign-extends입니다. GetTileFlags는 또한 32의 하위 비트만 signed Integer로 반환합니다. 이 호환 쌍은 tiledata의 전체 64 비트 계약을 제공하지 않습니다.

```csharp
case "convertintegertoflags":
                    return new InjectionValue(bridge.ConvertTileFlags(Arg(0), Arg(1))
                        .Select(flag => new InjectionValue(flag)).ToArray());
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. ConvertTileFlags

`ConvertTileFlags` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public string[] ConvertTileFlags(int group, long value) => Invoke(() =>
        {
            if (group != 1 && group != 2) return Array.Empty<string>();
            ulong flags = unchecked((ulong)value);
            return Enum.GetValues<TileFlag>()
                .Where(flag => flag != 0 && (flags & (ulong)flag) == (ulong)flag)
                .Select(flag => flag.ToString())
                .ToArray();
        });
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `ConvertTileFlags`.

외부 명령의 결과: 이름이 0이 아닌 TileFlag의 Array 라인, 해당 비트가 마스크에 완전히 존재합니다. 마스크 0는 빈 배열을 제공합니다.


## 예제

### 널 마스크

```vb
# 널 마스크
#
# 숫자 마스크 tile flags를 열거형 이름 TileFlag 배열로 구문 분석합니다.
#
# 0이 아닌 TileFlag라는 이름을 가진 Array 문자열. 해당 비트는 마스크에 완전히 존재합니다. 마스크 0는 빈 배열을 제공합니다.

SUB Main()
    # 마스크 0에는 0이 아닌 flag가 없습니다.

    # 마스크 0에는 0이 아닌 flag가 없습니다.
    VAR flags = UO.ConvertIntegerToFlags(1,0)
    UO.Print(STR(GetArrayLength(flags)))
END SUB
```

**매개변수 및 실행 설명:**

- 마스크 0에는 0이 아닌 flag가 없습니다.

### 낮은 비트 마스크

```vb
# 낮은 비트 마스크
#
# 숫자 마스크 tile flags를 열거형 이름 TileFlag 배열로 구문 분석합니다.
#
# 0이 아닌 TileFlag라는 이름을 가진 Array 문자열. 해당 비트는 마스크에 완전히 존재합니다. 마스크 0는 빈 배열을 제공합니다.

SUB Main()
    # 배열에는 선택한 마스크의 실제 이름 TileFlag가 포함됩니다.

    # 배열에는 선택한 마스크의 실제 이름 TileFlag가 포함됩니다.
    VAR flags = UO.ConvertIntegerToFlags(2,1)
    FOR i = 0 TO GetArrayLength(flags)-1
        UO.Print(flags[i])
    NEXT
END SUB
```

**매개변수 및 실행 설명:**

- 배열에는 선택한 마스크의 실제 이름 TileFlag가 포함됩니다.

### 잘못된 그룹

```vb
# 잘못된 그룹
#
# 숫자 마스크 tile flags를 열거형 이름 TileFlag 배열로 구문 분석합니다.
#
# 0이 아닌 TileFlag라는 이름을 가진 Array 문자열. 해당 비트는 마스크에 완전히 존재합니다. 마스크 0는 빈 배열을 제공합니다.

SUB Main()
    # 0 그룹은 이 명령에서 허용되지 않으며 빈 배열을 반환합니다.

    # 0 그룹은 이 명령에서 허용되지 않으며 빈 배열을 반환합니다.
    VAR flags = UO.ConvertIntegerToFlags(0,1)
    UO.Print(STR(GetArrayLength(flags)))
END SUB
```

**매개변수 및 실행 설명:**

- 0 그룹은 이 명령에서 허용되지 않으며 빈 배열을 반환합니다.

---

[ru](API-UO-ConvertIntegerToFlags) · [en](API-UO-ConvertIntegerToFlags-en) · [uk](API-UO-ConvertIntegerToFlags-uk) · [de](API-UO-ConvertIntegerToFlags-de) · [fr](API-UO-ConvertIntegerToFlags-fr) · [it](API-UO-ConvertIntegerToFlags-it) · [es](API-UO-ConvertIntegerToFlags-es) · [zh-tw](API-UO-ConvertIntegerToFlags-zh-tw) · [ja](API-UO-ConvertIntegerToFlags-ja) · [ko](API-UO-ConvertIntegerToFlags-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
