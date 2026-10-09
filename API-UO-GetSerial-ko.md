# UO.GetSerial

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

개체 이름을 serial로 확인하고 serial를 hex 문자열로 형식화합니다.

## 정확한 구문

```text
UO.GetSerial() -> String
UO.GetSerial(id:String) -> String
```

## 매개변수

- `id` — 선택적 문자열: 표준 별칭, 이름 AddObject 또는 숫자 텍스트(10진수/hex). 인수가 없으면 현재 문자의 serial가 사용됩니다.

## 반환값

"0x40001234" 형식의 String는 고유한 serial/ID 개체로, 0x 뒤에 8개의 hex 숫자가 있습니다. 해결되지 않은 이름은 "0x00000000"에 의해 지정됩니다. 이것은 type가 아닙니다. 해당 객체가 로드되지 않은 경우에도 숫자 텍스트의 형식이 지정됩니다. GetSerial는 ​​Exists 자체를 확인하지 않습니다.

## 동작

- 별칭 이름은 현재 스크립트/클라이언트 상태에서 읽혀집니다. 저장된 문자열 serial는 별칭이 이후에 다른 개체를 가리키는 경우 자동으로 변경되지 않습니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. GetSerial

개체 이름을 serial로 확인하고 serial를 hex 문자열로 형식화합니다. 별칭 이름은 현재 스크립트/클라이언트 상태에서 읽습니다. 별칭이 이후에 다른 객체를 가리키는 경우 저장된 문자열 serial는 자동으로 변경되지 않습니다.

```csharp
public string GetSerial() => NumberConversions.ToHex(bridge.Self);
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `GetSerial`.

#### 2. GetSerial

`GetSerial` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public string GetSerial(string id) => NumberConversions.ToHex(GetObject(id));
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `GetSerial`.

외부 명령의 결과: "0x40001234" 형식의 String - 고유한 serial/ID 개체, 0x 뒤의 8자리 hex. 해결되지 않은 이름은 "0x00000000"에 의해 지정됩니다. 이것은 type가 아닙니다. 해당 객체가 로드되지 않은 경우에도 숫자 텍스트의 형식이 지정됩니다. GetSerial는 ​​Exists 자체를 확인하지 않습니다.


## 예제

### ID 캐릭터 얻기

```vb
# ID 캐릭터 얻기
#
# 개체 이름을 serial로 확인하고 serial를 hex 문자열로 형식화합니다.
#
# "0x40001234" 형식의 String는 고유한 serial/ID 개체로, 0x 뒤에 8개의 hex 숫자가 있습니다. 해결되지 않은 이름은 "0x00000000"에
# 의해 지정됩니다. 이것은 type가 아닙니다. 해당 객체가 로드되지 않은 경우에도 숫자 텍스트의 형식이 지정됩니다. GetSerial는 ​​Exists 자체를 확인하지
# 않습니다.

SUB Main()
    # 매개변수가 없으며 self가 선택되었습니다.
    # serial - hex-문자열. 0x00000000 값은 serial 문자가 없음을 의미합니다.

    # 매개변수가 없으며 self가 선택되었습니다.
    VAR serial = UO.GetSerial()
    UO.Print(serial)
END SUB
```

**매개변수 및 실행 설명:**

- 매개변수가 없으며 self가 선택되었습니다.
- serial - hex-문자열. 0x00000000 값은 serial 문자가 없음을 의미합니다.

### 선택한 성을 사용하는 것이 안전합니다.

```vb
# 선택한 성을 사용하는 것이 안전합니다.
#
# 개체 이름을 serial로 확인하고 serial를 hex 문자열로 형식화합니다.
#
# "0x40001234" 형식의 String는 고유한 serial/ID 개체로, 0x 뒤에 8개의 hex 숫자가 있습니다. 해결되지 않은 이름은 "0x00000000"에
# 의해 지정됩니다. 이것은 type가 아닙니다. 해당 객체가 로드되지 않은 경우에도 숫자 텍스트의 형식이 지정됩니다. GetSerial는 ​​Exists 자체를 확인하지
# 않습니다.

SUB Main()
    # id="lasttarget"는 마지막 대상의 serial로 해석됩니다.
    # Exists는 객체의 존재를 확인하고, GetName는 클라이언트에 알려진 객체의 이름을 읽습니다.

    # id="lasttarget"는 마지막 대상의 serial로 해석됩니다.
    VAR serial = UO.GetSerial('lasttarget')
    IF UO.Exists(serial) THEN
        UO.Print(UO.GetName(serial))
    ELSE
        UO.Print('Target is not loaded')
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- id="lasttarget"는 마지막 대상의 serial로 해석됩니다.
- Exists는 객체의 존재를 확인하고, GetName는 클라이언트에 알려진 객체의 이름을 읽습니다.

### 숫자 표현 비교

```vb
# 숫자 표현 비교
#
# 개체 이름을 serial로 확인하고 serial를 hex 문자열로 형식화합니다.
#
# "0x40001234" 형식의 String는 고유한 serial/ID 개체로, 0x 뒤에 8개의 hex 숫자가 있습니다. 해결되지 않은 이름은 "0x00000000"에
# 의해 지정됩니다. 이것은 type가 아닙니다. 해당 객체가 로드되지 않은 경우에도 숫자 텍스트의 형식이 지정됩니다. GetSerial는 ​​Exists 자체를 확인하지
# 않습니다.

SUB Main()
    # id는 10진수 serial 1073746484를 포함하는 문자열입니다.
    # 결과 0x40001234는 형식을 보여줍니다. 이것은 숫자의 예이며 객체를 생성하지 않으며 객체의 존재를 보장하지 않습니다.

    # id는 10진수 serial 1073746484를 포함하는 문자열입니다.
    VAR serial = UO.GetSerial('1073746484')
    UO.Print(serial)
END SUB
```

**매개변수 및 실행 설명:**

- id는 10진수 serial 1073746484를 포함하는 문자열입니다.
- 결과 0x40001234는 형식을 보여줍니다. 이것은 숫자의 예이며 객체를 생성하지 않으며 객체의 존재를 보장하지 않습니다.

---

[ru](API-UO-GetSerial) · [en](API-UO-GetSerial-en) · [uk](API-UO-GetSerial-uk) · [de](API-UO-GetSerial-de) · [fr](API-UO-GetSerial-fr) · [it](API-UO-GetSerial-it) · [es](API-UO-GetSerial-es) · [zh-tw](API-UO-GetSerial-zh-tw) · [ja](API-UO-GetSerial-ja) · [ko](API-UO-GetSerial-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
