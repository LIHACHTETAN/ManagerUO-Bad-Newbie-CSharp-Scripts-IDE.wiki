# UO.GetAltName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

클라이언트에게 알려진 캐릭터의 직함(예: 이름 뒤의 직업 또는 서명)을 읽습니다.

## 정확한 구문

```text
UO.GetAltName(ObjID:Any) -> Any
```

## 매개변수

- `ObjID` — type나 cliloc가 아닌 필수 serial/ID 개체입니다. Integer, 10진수/hex-문자열, self, backpack, lasttarget, finditem 또는 이름 AddObject가 허용됩니다. 0는 물체가 없음을 의미합니다.

## 반환값

String — Mobile의 Title 필드 텍스트입니다. 제목을 알 수 없거나 개체가 문자가 아니거나 ID가 누락된 경우 빈 문자열입니다. serial도 아니고 전체 이름도 아니고 속성 배열도 아닙니다. GetAltName는 GetTitle와 동일한 필드를 사용합니다.

## 동작

- 호출 자체는 로컬 데이터를 읽고 서버를 기다리지 않으며 단일 클릭을 보내지 않습니다. 이름/직위를 요청하려면 ClickOnObject를 별도로 사용하세요. 응답은 비동기적으로 옵니다.
- 기존 문자에는 빈 문자열도 허용됩니다. Exists 검사는 객체가 로드되었는지 여부라는 또 다른 질문에 답합니다.
- 기본 디렉터리:  이 구현에서 대체 이름은 캐릭터의 Title 필드에 매핑됩니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ExecuteClientApiCompatibility

클라이언트에게 알려진 캐릭터의 직함(예: 이름 뒤의 직업 또는 서명)을 읽습니다. 이 단계에서는 `GetAltName`가 호출됩니다. 호출 자체는 로컬 데이터를 읽고 서버를 기다리지 않으며 단일 클릭을 보내지 않습니다. 이름/직함을 요청하려면 ClickOnObject를 별도로 사용하세요. 응답은 비동기적으로 옵니다. 기존 문자에는 빈 문자열도 허용됩니다. Exists 검사는 객체가 로드되었는지 여부라는 또 다른 질문에 답합니다. 기본 디렉터리:  이 구현에서 대체 이름은 캐릭터의 Title 필드에 매핑됩니다.

```csharp
case "getaltname": return new InjectionValue(bridge.GetAltName(Arg(0)));
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. GetAltName

`GetAltName` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public string GetAltName(int id) => GetTitle(id);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetAltName`.

외부 명령의 결과: String - Mobile의 Title 필드 텍스트. 제목을 알 수 없거나 개체가 문자가 아니거나 ID가 누락된 경우 빈 문자열입니다. serial도 아니고 전체 이름도 아니고 속성 배열도 아닙니다. GetAltName는 GetTitle와 동일한 필드를 사용합니다.


## 예제

### 캐릭터의 제목

```vb
# 캐릭터의 제목
#
# 클라이언트에게 알려진 캐릭터의 직함(예: 이름 뒤의 직업 또는 서명)을 읽습니다.
#
# String — Mobile의 Title 필드 텍스트입니다. 제목을 알 수 없거나 개체가 문자가 아니거나 ID가 누락된 경우 빈 문자열입니다. serial도 아니고 전체
# 이름도 아니고 속성 배열도 아닙니다. GetAltName는 GetTitle와 동일한 필드를 사용합니다.

SUB Main()
    # ObjID=self는 현재 클라이언트의 캐릭터입니다.
    # title에는 제목만 포함됩니다. 빈 필드는 스크립트 오류를 ​​의미하지 않습니다.

    # ObjID=self는 현재 클라이언트의 캐릭터입니다.
    VAR title = UO.GetAltName('self')
    UO.Print(title)
END SUB
```

**매개변수 및 실행 설명:**

- ObjID=self는 현재 클라이언트의 캐릭터입니다.
- title에는 제목만 포함됩니다. 빈 필드는 스크립트 오류를 ​​의미하지 않습니다.

### 선택한 캐릭터를 확인하세요

```vb
# 선택한 캐릭터를 확인하세요
#
# 클라이언트에게 알려진 캐릭터의 직함(예: 이름 뒤의 직업 또는 서명)을 읽습니다.
#
# String — Mobile의 Title 필드 텍스트입니다. 제목을 알 수 없거나 개체가 문자가 아니거나 ID가 누락된 경우 빈 문자열입니다. serial도 아니고 전체
# 이름도 아니고 속성 배열도 아닙니다. GetAltName는 GetTitle와 동일한 필드를 사용합니다.

SUB Main()
    # ObjID=id — 마지막 대상의 serial입니다. GetName와 제목은 별도로 읽습니다.
    # 항목 대상에는 Title 필드가 없으며 빈 문자열을 제공합니다.

    # ObjID=id — 마지막 대상의 serial입니다. GetName와 제목은 별도로 읽습니다.
    VAR id = UO.GetSerial('lasttarget')
    IF UO.Exists(id) THEN
        VAR title = UO.GetAltName(id)
        IF title <> '' THEN
            UO.Print(UO.GetName(id) + ' ' + title)
        END IF
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- ObjID=id — 마지막 대상의 serial입니다. GetName와 제목은 별도로 읽습니다.
- 항목 대상에는 Title 필드가 없으며 빈 문자열을 제공합니다.

### 읽기 전에 이름을 요청하세요

```vb
# 읽기 전에 이름을 요청하세요
#
# 클라이언트에게 알려진 캐릭터의 직함(예: 이름 뒤의 직업 또는 서명)을 읽습니다.
#
# String — Mobile의 Title 필드 텍스트입니다. 제목을 알 수 없거나 개체가 문자가 아니거나 ID가 누락된 경우 빈 문자열입니다. serial도 아니고 전체
# 이름도 아니고 속성 배열도 아닙니다. GetAltName는 GetTitle와 동일한 필드를 사용합니다.

SUB Main()
    # 350 — 한 번의 클릭 후 밀리초 단위의 일시 중지 예; 이는 getter 매개변수가 아닙니다.
    # 서버가 나중에 응답할 수도 있고 소유권을 전송하지 않을 수도 있습니다. 빈 문자열 처리를 유지합니다.

    # 350 — 한 번의 클릭 후 밀리초 단위의 일시 중지 예; 이는 getter 매개변수가 아닙니다.
    VAR id = UO.GetSerial('lasttarget')
    IF UO.Exists(id) THEN
        UO.ClickOnObject(id)
        UO.Wait(350)
        UO.Print(UO.GetAltName(id))
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 350 — 한 번의 클릭 후 밀리초 단위의 일시 중지 예; 이는 getter 매개변수가 아닙니다.
- 서버가 나중에 응답할 수도 있고 소유권을 전송하지 않을 수도 있습니다. 빈 문자열 처리를 유지합니다.

---

[ru](API-UO-GetAltName) · [en](API-UO-GetAltName-en) · [uk](API-UO-GetAltName-uk) · [de](API-UO-GetAltName-de) · [fr](API-UO-GetAltName-fr) · [it](API-UO-GetAltName-it) · [es](API-UO-GetAltName-es) · [zh-tw](API-UO-GetAltName-zh-tw) · [ja](API-UO-GetAltName-ja) · [ko](API-UO-GetAltName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
