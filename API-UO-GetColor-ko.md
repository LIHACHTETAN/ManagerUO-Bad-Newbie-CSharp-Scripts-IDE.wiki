# UO.GetColor

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

hue 개체를 읽고 16진수 문자열로 형식을 지정합니다.

## 정확한 구문

```text
UO.GetColor() -> String
UO.GetColor(id:Any) -> String
```

## 매개변수

- `id` — graphic/type가 아닌 Serial/ID 개체입니다. 숫자, hex-문자열, 표준 이름 self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse 또는 이름 AddObject. 별칭을 설정해야 합니다. 존재 여부는 Exists로 확인됩니다. 인수가 없는 등록 양식은 self를 사용합니다.

## 반환값

"0x0481" - hue/색상 코드 형식의 String, 0x 뒤의 4자리 hex. 누락된 객체의 경우 "0x0000"가 반환됩니다. 도색되지 않은 항목에도 동일한 코드가 발생합니다. 색상이 graphic/type 또는 serial 고유의 색상이 아닙니다.

## 동작

- 클라이언트에 이미 알려진 최신 데이터를 읽습니다. 업데이트 요청이 서버로 전송되지 않습니다.
- 알 수 없는 개체와 아직 검색되지 않은 속성은 null/빈 값을 가질 수 있습니다. Exists 및 특정 동작의 조건을 확인하세요.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. GetColor

hue 개체를 읽고 16진수 문자열로 형식을 지정합니다. 클라이언트에 이미 알려진 최신 데이터를 읽습니다. 업데이트 요청이 서버로 전송되지 않습니다. 알 수 없는 개체와 아직 검색되지 않은 속성은 null/빈 값을 가질 수 있습니다. Exists와 특정 동작의 조건을 확인하세요.

```csharp
public string GetColor() => GetColor(new InjectionValue(bridge.Self));
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `GetColor`.

#### 2. GetColor

`GetColor` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. 이 단계에서는 `GetColor`가 호출됩니다.

```csharp
public string GetColor(InjectionValue id) => NumberConversions.ToHex((short)bridge.GetColor(GetObject(id)));
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `GetColor`.

#### 3. GetColor

`GetColor` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public int GetColor(int id) => WithEntity(id, e => e.Hue);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetColor`.

외부 명령의 결과: "0x0481" - hue/색상 코드 형식의 String, 0x 뒤의 4자리 hex. 누락된 객체의 경우 "0x0000"가 반환됩니다. 도색되지 않은 항목에도 동일한 코드가 발생합니다. 색상이 graphic/type 또는 serial 고유의 색상이 아닙니다.


## 예제

### 마지막 항목의 색상을 알아보세요

```vb
# 마지막 항목의 색상을 알아보세요
#
# hue 개체를 읽고 16진수 문자열로 형식을 지정합니다.
#
# "0x0481" - hue/색상 코드 형식의 String, 0x 뒤의 4자리 hex. 누락된 객체의 경우 "0x0000"가 반환됩니다. 도색되지 않은 항목에도 동일한
# 코드가 발생합니다. 색상이 graphic/type 또는 serial 고유의 색상이 아닙니다.

SUB Main()
    # id=lastobject - 마지막으로 사용한 개체입니다.
    # 결과는 이미 hex 문자열이며 Int2Hex가 필요하지 않습니다.

    # id=lastobject - 마지막으로 사용한 개체입니다.
    VAR hue = UO.GetColor('lastobject')
    UO.Print(hue)
END SUB
```

**매개변수 및 실행 설명:**

- id=lastobject - 마지막으로 사용한 개체입니다.
- 결과는 이미 hex 문자열이며 Int2Hex가 필요하지 않습니다.

### 같은 색깔의 물건을 찾아보세요

```vb
# 같은 색깔의 물건을 찾아보세요
#
# hue 개체를 읽고 16진수 문자열로 형식을 지정합니다.
#
# "0x0481" - hue/색상 코드 형식의 String, 0x 뒤의 4자리 hex. 누락된 객체의 경우 "0x0000"가 반환됩니다. 도색되지 않은 항목에도 동일한
# 코드가 발생합니다. 색상이 graphic/type 또는 serial 고유의 색상이 아닙니다.

SUB Main()
    # type와 hue는 샘플의 다른 특성입니다. FindType는 hex 표현을 모두 허용합니다.
    # match - serial 또는 빈 문자열을 찾았습니다. 색상은 type를 대체하지 않습니다.

    # type와 hue는 샘플의 다른 특성입니다. FindType는 hex 표현을 모두 허용합니다.
    VAR sample = UO.GetSerial('lastobject')
    IF UO.Exists(sample) THEN
        VAR type = UO.GetGraphic(sample)
        VAR hue = UO.GetColor(sample)
        VAR match = UO.FindType(type, hue, 'backpack')
        UO.Print(match)
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- type와 hue는 샘플의 다른 특성입니다. FindType는 hex 표현을 모두 허용합니다.
- match - serial 또는 빈 문자열을 찾았습니다. 색상은 type를 대체하지 않습니다.

### 비교를 위해 hue를 정수로 변환

```vb
# 비교를 위해 hue를 정수로 변환
#
# hue 개체를 읽고 16진수 문자열로 형식을 지정합니다.
#
# "0x0481" - hue/색상 코드 형식의 String, 0x 뒤의 4자리 hex. 누락된 객체의 경우 "0x0000"가 반환됩니다. 도색되지 않은 항목에도 동일한
# 코드가 발생합니다. 색상이 graphic/type 또는 serial 고유의 색상이 아닙니다.

SUB Main()
    # GetColor는 self를 읽습니다. Hex2Int는 hex 텍스트를 Integer로 변환합니다.
    # null hue 자체는 캐릭터가 세계에 존재하는지 여부를 나타내지 않습니다.

    # GetColor는 self를 읽습니다. Hex2Int는 hex 텍스트를 Integer로 변환합니다.
    VAR hue = UO.Hex2Int(UO.GetColor('self'))
    IF hue = 0 THEN
        UO.Print('Hue is zero')
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- GetColor는 self를 읽습니다. Hex2Int는 hex 텍스트를 Integer로 변환합니다.
- null hue 자체는 캐릭터가 세계에 존재하는지 여부를 나타내지 않습니다.

---

[ru](API-UO-GetColor) · [en](API-UO-GetColor-en) · [uk](API-UO-GetColor-uk) · [de](API-UO-GetColor-de) · [fr](API-UO-GetColor-fr) · [it](API-UO-GetColor-it) · [es](API-UO-GetColor-es) · [zh-tw](API-UO-GetColor-zh-tw) · [ja](API-UO-GetColor-ja) · [ko](API-UO-GetColor-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
