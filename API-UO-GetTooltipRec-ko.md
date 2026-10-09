# UO.GetTooltipRec

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

각 항목의 cliloc ID와 치환 매개변수를 포함한 객체의 구조화된 속성을 읽습니다.

## 정확한 구문

```text
UO.GetTooltipRec(ObjID:Any) -> Array
```

## 매개변수

- `ObjID` — 필수 객체 serial이며 graphic/type 또는 cliloc ID가 아닙니다. 정수, 10진수·16진수 문자열, self, backpack, lasttarget, finditem, AddObject 이름을 받습니다. 0은 객체 없음을 뜻합니다.

## 반환값

Array<Array>: 각 행은 [clilocID:Integer, parameters:Array<String>]입니다. rows[i][0]은 메시지 ID, rows[i][1]은 매개변수 배열입니다. GetArrayLength(rows)는 속성 개수입니다. 수신된 기록이 없거나 ObjID=0이면 빈 배열을 반환합니다. 객체 serial 목록이 아닙니다.

## 동작

- 캐시 데이터는 즉시 반환합니다. OPL이 없으면 요청 후 최대 120밀리초 기다립니다. 프로시저 취소는 대기를 중단합니다. 이미 알려진 빈 OPL은 즉시 반환합니다.
- BASIC 배열로 TClilocRec를 표현합니다. Count는 GetArrayLength(rows), Items는 각 행입니다. 앞쪽 전송용 탭은 건너뛰고 중간의 빈 매개변수 위치는 유지합니다. #숫자는 현지화용 문자열로 남습니다. 매개변수가 없으면 빈 배열입니다. 반환값을 수정해도 클라이언트 캐시는 바뀌지 않습니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteClientApiCompatibility

구조화된 속성(cliloc ID 및 각 레코드 OPL의 매개변수)을 읽습니다.

등록된 양식:
```text
UO.GetTooltipRec(ObjID:Any) -> Array
```

외부 디렉터리의 데이터 TClilocRec는 문자열 배열인 BASIC를 통해 표현됩니다. Count는 GetArrayLength(rows), Items[i].ClilocID - rows[i][0], Items[i].Params -에 해당합니다. rows[i][1].

테스트된 조각 C#:
```csharp
case "gettooltiprec":
                    return new InjectionValue(bridge.GetTooltipRecords(Arg(0)).Select(entry =>
                        new InjectionValue(new[]
                        {
                            new InjectionValue(entry.ClilocID),
                            new InjectionValue(entry.Parameters.Select(value => new InjectionValue(value)).ToArray())
                        })).ToArray());
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

Array<Array>는 대지 경계선의 별도 스냅샷입니다. 각 줄은 [clilocID:Integer, parameters:Array<String>]와 같습니다. rows[i][0]는 현지화된 메시지 번호이고, rows[i][1]는 매개변수 배열입니다. GetArrayLength(rows) — 속성 수; GetArrayLength(parameters) — 한 속성의 매개변수 수입니다. ObjID=0이거나 수신된 레코드가 없는 경우 빈 배열입니다. 이것은 ID 항목 목록이나 완성된 텍스트가 아닙니다.


## 예제

### 속성 ID 나열

```vb
# 속성 ID 나열
#
# 각 항목의 cliloc ID와 치환 매개변수를 포함한 객체의 구조화된 속성을 읽습니다.
#
# Array<Array>: 각 행은 [clilocID:Integer, parameters:Array<String>]입니다. rows[i][0]은 메시지 ID,
# rows[i][1]은 매개변수 배열입니다. GetArrayLength(rows)는 속성 개수입니다. 수신된 기록이 없거나 ObjID=0이면 빈 배열을 반환합니다. 객체
# serial 목록이 아닙니다.

SUB Main()
    # ObjID=lasttarget으로 객체를 선택합니다. i는 0부터 시작하며 row[0]은 cliloc ID입니다. 빈 배열에서는 반복문을 실행하지 않습니다.

    VAR rows = UO.GetTooltipRec('lasttarget')
    VAR i = 0
    WHILE i < GetArrayLength(rows)
        VAR row = rows[i]
        UO.Print('Cliloc: ' + STR(row[0]))
        i = i + 1
    WEND
END SUB
```

**매개변수 및 실행 설명:**

- ObjID=lasttarget으로 객체를 선택합니다. i는 0부터 시작하며 row[0]은 cliloc ID입니다. 빈 배열에서는 반복문을 실행하지 않습니다.

### 각 속성 번역

```vb
# 각 속성 번역
#
# 각 항목의 cliloc ID와 치환 매개변수를 포함한 객체의 구조화된 속성을 읽습니다.
#
# Array<Array>: 각 행은 [clilocID:Integer, parameters:Array<String>]입니다. rows[i][0]은 메시지 ID,
# rows[i][1]은 매개변수 배열입니다. GetArrayLength(rows)는 속성 개수입니다. 수신된 기록이 없거나 ObjID=0이면 빈 배열을 반환합니다. 객체
# serial 목록이 아닙니다.

SUB Main()
    # GetClilocByID에 ClilocID=row[0], Params=row[1]을 순서대로 전달합니다. 전체 행을 Params로 전달하지 마세요.

    VAR rows = UO.GetTooltipRec('lasttarget')
    VAR i = 0
    WHILE i < GetArrayLength(rows)
        VAR row = rows[i]
        VAR text = UO.GetClilocByID(row[0], row[1])
        UO.Print(text)
        i = i + 1
    WEND
END SUB
```

**매개변수 및 실행 설명:**

- GetClilocByID에 ClilocID=row[0], Params=row[1]을 순서대로 전달합니다. 전체 행을 Params로 전달하지 마세요.

### 숫자 매개변수 읽기

```vb
# 숫자 매개변수 읽기
#
# 각 항목의 cliloc ID와 치환 매개변수를 포함한 객체의 구조화된 속성을 읽습니다.
#
# Array<Array>: 각 행은 [clilocID:Integer, parameters:Array<String>]입니다. rows[i][0]은 메시지 ID,
# rows[i][1]은 매개변수 배열입니다. GetArrayLength(rows)는 속성 개수입니다. 수신된 기록이 없거나 ObjID=0이면 빈 배열을 반환합니다. 객체
# serial 목록이 아닙니다.

SUB Main()
    # wanted=1060401은 예시 속성 ID이므로 바꾸세요. args[0]은 String입니다. Val 전에 길이와 IsNumeric을 확인하세요. 매개변수가 텍스트나
    # #cliloc일 수도 있습니다.

    VAR rows = UO.GetTooltipRec('lasttarget')
    VAR wanted = 1060401
    VAR i = 0
    WHILE i < GetArrayLength(rows)
        VAR row = rows[i]
        VAR args = row[1]
        IF row[0] = wanted AND GetArrayLength(args) > 0 THEN
            IF IsNumeric(args[0]) THEN
                UO.Print('Value: ' + STR(Val(args[0])))
            END IF
        END IF
        i = i + 1
    WEND
END SUB
```

**매개변수 및 실행 설명:**

- wanted=1060401은 예시 속성 ID이므로 바꾸세요. args[0]은 String입니다. Val 전에 길이와 IsNumeric을 확인하세요. 매개변수가 텍스트나 #cliloc일 수도 있습니다.

---

[ru](API-UO-GetTooltipRec) · [en](API-UO-GetTooltipRec-en) · [uk](API-UO-GetTooltipRec-uk) · [de](API-UO-GetTooltipRec-de) · [fr](API-UO-GetTooltipRec-fr) · [it](API-UO-GetTooltipRec-it) · [es](API-UO-GetTooltipRec-es) · [zh-tw](API-UO-GetTooltipRec-zh-tw) · [ja](API-UO-GetTooltipRec-ja) · [ko](API-UO-GetTooltipRec-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
