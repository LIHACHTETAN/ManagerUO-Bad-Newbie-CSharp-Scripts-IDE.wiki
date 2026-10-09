# UO.GetClilocByID

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

게임 파일에서 cliloc 템플릿을 변환하고 전달된 매개변수를 대체합니다.

## 정확한 구문

```text
UO.GetClilocByID(ClilocID:Any, Params:Any) -> Any
```

## 매개변수

- `ClilocID` — 필수 Integer는 객체의 serial나 graphic가 아닌 현지화된 메시지의 ID입니다. 예를 들어, row[0]의 숫자는 GetTooltipRec를 결과로 나타냅니다.
- `Params` — ~1_...~, ~2_...~ 순서로 Array<String> 대체가 필수입니다. 하나의 스칼라 값이 허용됩니다. 이는 하나의 문자열로 구성된 배열이 됩니다. 매개변수가 없는 템플릿의 경우 빈 문자열을 전달할 수 있습니다. #number 요소는 다른 cliloc를 나타냅니다. 요소는 문자열로 변환됩니다. 문자열을 명시적으로 전달하는 것이 좋습니다.

## 반환값

String - Params의 대체품으로 번역된 템플릿입니다. cliloc 로더가 없으면 빈 문자열이 반환됩니다. ID를 알 수 없는 경우 로드된 ClilocLoader는 이 번호와 대체 매개변수가 포함된 진단 텍스트 MegaCliloc: missing를 반환합니다. cliloc ID 또는 성공 기호를 반환하지 않습니다.

## 동작

- 게임 파일을 읽고 네트워크 요청을 보내지 않습니다. Params는 탭으로 연결되어 ClilocLoader로 전송됩니다. 외부 함수 DWScript에는 Params가 없는 추가 형식이 있습니다. 이 BASIC 등록에는 두 인수가 모두 필요합니다.
- 객체 속성의 경우 먼저 GetTooltipRec(ObjID): 메시지 번호와 객체가 다릅니다. ID. 모든 속성의 완성된 텍스트를 보려면 GetTooltip(ObjID)를 사용하세요.
- 기본 디렉터리: 

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ExecuteClientApiCompatibility

게임 파일에서 cliloc 템플릿을 변환하고 전달된 매개변수를 대체합니다. 이 단계에서는 `GetClilocById`가 호출됩니다. 게임 파일을 읽고 네트워크 요청을 보내지 않습니다. Params는 탭으로 연결되어 ClilocLoader로 전송됩니다. 외부 함수 DWScript에는 Params가 없는 추가 형식이 있습니다. 이 BASIC 등록에는 두 인수가 모두 필요합니다. 객체 속성의 경우 먼저 GetTooltipRec(ObjID): 메시지 번호와 객체가 다릅니다. ID. 모든 속성의 완성된 텍스트를 보려면 GetTooltip(ObjID)를 사용하세요. 기본 참조: 

```csharp
case "getclilocbyid":
                    return new InjectionValue(bridge.GetClilocById(Arg(0), StringArrayArg(1)));
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. GetClilocById

`GetClilocById` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public string GetClilocById(int clilocId, string[] parameters) => Invoke(() =>
            Client.UO.FileManager?.Clilocs?.Translate(clilocId, string.Join("\t", parameters ?? Array.Empty<string>()))
            ?? string.Empty);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetClilocById`.

외부 명령의 결과: String - Params의 대체 항목으로 변환된 템플릿입니다. cliloc 로더가 없으면 빈 문자열이 반환됩니다. ID를 알 수 없는 경우 로드된 ClilocLoader는 이 번호와 대체 매개변수가 포함된 진단 텍스트 MegaCliloc: missing를 반환합니다. cliloc ID 또는 성공 기호를 반환하지 않습니다.


## 예제

### 와일드카드가 없는 패턴

```vb
# 와일드카드가 없는 패턴
#
# 게임 파일에서 cliloc 템플릿을 변환하고 전달된 매개변수를 대체합니다.
#
# String - Params의 대체품으로 번역된 템플릿입니다. cliloc 로더가 없으면 빈 문자열이 반환됩니다. ID를 알 수 없는 경우 로드된
# ClilocLoader는 이 번호와 대체 매개변수가 포함된 진단 텍스트 MegaCliloc: missing를 반환합니다. cliloc ID 또는 성공 기호를 반환하지
# 않습니다.

SUB Main()
    # ClilocID=1042971 - 예시 번호; 필요한 것으로 교체하십시오. Params는 유일한 빈 값으로 전달된 빈 문자열입니다.
    # 와일드카드 표시가 없는 패턴의 경우 빈 매개변수는 텍스트를 변경하지 않습니다. 템플릿에 데이터가 필요한 경우 다음 예와 같이 배열을 전달합니다.

    # ClilocID=1042971 - 예시 번호; 필요한 것으로 교체하십시오. Params는 유일한 빈 값으로 전달된 빈 문자열입니다.
    VAR text = UO.GetClilocByID(1042971, '')
    UO.Print(text)
END SUB
```

**매개변수 및 실행 설명:**

- ClilocID=1042971 - 예시 번호; 필요한 것으로 교체하십시오. Params는 유일한 빈 값으로 전달된 빈 문자열입니다.
- 와일드카드 표시가 없는 패턴의 경우 빈 매개변수는 텍스트를 변경하지 않습니다. 템플릿에 데이터가 필요한 경우 다음 예와 같이 배열을 전달합니다.

### 두 개의 값 전달

```vb
# 두 개의 값 전달
#
# 게임 파일에서 cliloc 템플릿을 변환하고 전달된 매개변수를 대체합니다.
#
# String - Params의 대체품으로 번역된 템플릿입니다. cliloc 로더가 없으면 빈 문자열이 반환됩니다. ID를 알 수 없는 경우 로드된
# ClilocLoader는 이 번호와 대체 매개변수가 포함된 진단 텍스트 MegaCliloc: missing를 반환합니다. cliloc ID 또는 성공 기호를 반환하지
# 않습니다.

SUB Main()
    # ClilocID=1042971는 템플릿의 예입니다. args[0], args[1]는 첫 번째와 두 번째 파라미터의 위치를 ​​차지합니다.
    # 인덱스 DIM[1]는 0부터 1까지 두 개의 요소를 생성합니다. 적절한 매개변수가 필요한 ID 템플릿을 사용하세요.

    # ClilocID=1042971는 템플릿의 예입니다. args[0], args[1]는 첫 번째와 두 번째 파라미터의 위치를 ​​차지합니다.
    DIM args[1]
    args[0] = 'iron'
    args[1] = 'ingot'
    UO.Print(UO.GetClilocByID(1042971, args))
END SUB
```

**매개변수 및 실행 설명:**

- ClilocID=1042971는 템플릿의 예입니다. args[0], args[1]는 첫 번째와 두 번째 파라미터의 위치를 ​​차지합니다.
- 인덱스 DIM[1]는 0부터 1까지 두 개의 요소를 생성합니다. 적절한 매개변수가 필요한 ID 템플릿을 사용하세요.

### 첫 번째 부동산 번역

```vb
# 첫 번째 부동산 번역
#
# 게임 파일에서 cliloc 템플릿을 변환하고 전달된 매개변수를 대체합니다.
#
# String - Params의 대체품으로 번역된 템플릿입니다. cliloc 로더가 없으면 빈 문자열이 반환됩니다. ID를 알 수 없는 경우 로드된
# ClilocLoader는 이 번호와 대체 매개변수가 포함된 진단 텍스트 MegaCliloc: missing를 반환합니다. cliloc ID 또는 성공 기호를 반환하지
# 않습니다.

SUB Main()
    # 첫 번째 인수는 clilocID 속성입니다. 두 번째는 완성된 배열 Params입니다.
    # 하나 이상의 레코드가 있는지 확인됩니다. 모든 매개변수는 서버로부터 수신되며 해당 ID와 함께 전송됩니다.

    # 첫 번째 인수는 clilocID 속성입니다. 두 번째는 완성된 배열 Params입니다.
    VAR rows = UO.GetTooltipRec('lasttarget')
    IF GetArrayLength(rows) > 0 THEN
        VAR row = rows[0]
        UO.Print(UO.GetClilocByID(row[0], row[1]))
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 첫 번째 인수는 clilocID 속성입니다. 두 번째는 완성된 배열 Params입니다.
- 하나 이상의 레코드가 있는지 확인됩니다. 모든 매개변수는 서버로부터 수신되며 해당 ID와 함께 전송됩니다.

---

[ru](API-UO-GetClilocByID) · [en](API-UO-GetClilocByID-en) · [uk](API-UO-GetClilocByID-uk) · [de](API-UO-GetClilocByID-de) · [fr](API-UO-GetClilocByID-fr) · [it](API-UO-GetClilocByID-it) · [es](API-UO-GetClilocByID-es) · [zh-tw](API-UO-GetClilocByID-zh-tw) · [ja](API-UO-GetClilocByID-ja) · [ko](API-UO-GetClilocByID-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
