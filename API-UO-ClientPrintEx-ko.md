# UO.ClientPrintEx

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

불러온 오브젝트 위에 자신만 볼 수 있는 글자를 표시합니다. 선택 대상 표시나 캐릭터 경고에 사용합니다. 캐릭터 발언이나 화면 아래 메시지와 다릅니다.

## 정확한 구문

```text
UO.ClientPrintEx(SenderID:Any, Color:Any, Font:Any, Text:Any) -> Unit
```

## 매개변수

- `SenderID` — 오브젝트 serial이며 graphic/type이나 좌표가 아닙니다. 세 인수 UO.CharPrint는 self, lasttarget, 저장한 오브젝트 이름도 해석합니다. UO.ClientPrintEx의 SenderID는 UO.Hex2Int(UO.GetSerial("self")) 같은 숫자가 필요하며 문자열 별칭을 해석하지 않습니다.
- `Color` — RGB가 아닌 UO hue입니다. 하위 16비트를 사용하며 예는 0x0044입니다. -1은 0xFFFF가 되며 모든 색상 필터가 아닙니다. ConColor는 사용하지 않습니다.
- `Font` — UO 글꼴 번호이며 포인트 크기나 Windows 글꼴 이름이 아닙니다. 0..255로 제한되며 사용 가능한 글꼴은 게임 파일에 따라 다릅니다. 예제는 3을 사용합니다.
- `Text` — 메시지 문자열입니다. 숫자는 CStr로 명시적으로 연결하세요. 이름과 좌표는 자동으로 치환되지 않습니다. 따옴표는 문자열 경계이며 전송되지 않습니다.

## 반환값

Unit: 반환값이 없습니다. 별도 줄에서 호출하세요. 결과는 True/False, serial, 수량이 아닙니다. 호출 종료가 서버 응답을 보장하지 않습니다.

## 동작

- 대상이 불러온 세계에 존재하고 삭제되지 않아야 합니다. 빈 문자열이나 없는 대상은 그리지 않습니다. 서버에서 오브젝트를 불러오는 명령이 아닙니다. 다른 플레이어나 서버는 글자를 받지 않습니다. 그래픽 창이 없으면 세계 표시를 볼 수 없으므로 진단에는 관리자 시스템 저널을 사용하세요.
- UO.CharPrint(color, msg)는 자신을, UO.CharPrint(id, color, msg)는 지정 대상을 선택합니다. 둘 다 글꼴 3입니다. UO.ClientPrintEx는 SenderID, Color, Font, Text 네 인수가 모두 필요합니다.
- UO 글꼴 번호이며 포인트 크기나 Windows 글꼴 이름이 아닙니다. 0..255로 제한되며 사용 가능한 글꼴은 게임 파일에 따라 다릅니다. 예제는 3을 사용합니다.
- GetSerial은 16진수 문자열을 반환합니다. 숫자 0과 비교하기 전에 Hex2Int로 Integer로 바꾸세요. 문자열 "0x00000000"을 정수 0과 직접 비교하지 마세요.
- [UO.Print](API-UO-Print-ko) · [UO.CharPrint](API-UO-CharPrint-ko) · [UO.ClientPrintEx](API-UO-ClientPrintEx-ko) · [UO.AddToSystemJournalEx](API-UO-AddToSystemJournalEx-ko)

### 내부 함수: 호출부터 결과까지

불러온 오브젝트 위에 자신만 볼 수 있는 글자를 표시합니다. 선택 대상 표시나 캐릭터 경고에 사용합니다. 캐릭터 발언이나 화면 아래 메시지와 다릅니다.

#### 1. ExecuteClientApiCompatibility

오브젝트 serial이며 graphic/type이나 좌표가 아닙니다. 세 인수 UO.CharPrint는 self, lasttarget, 저장한 오브젝트 이름도 해석합니다. UO.ClientPrintEx의 SenderID는 UO.Hex2Int(UO.GetSerial("self")) 같은 숫자가 필요하며 문자열 별칭을 해석하지 않습니다.

UO.CharPrint(color, msg)는 자신을, UO.CharPrint(id, color, msg)는 지정 대상을 선택합니다. 둘 다 글꼴 3입니다. UO.ClientPrintEx는 SenderID, Color, Font, Text 네 인수가 모두 필요합니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 함수 `ExecuteClientApiCompatibility`.

#### 2. CharPrintEx

RGB가 아닌 UO hue입니다. 하위 16비트를 사용하며 예는 0x0044입니다. -1은 0xFFFF가 되며 모든 색상 필터가 아닙니다. ConColor는 사용하지 않습니다. UO 글꼴 번호이며 포인트 크기나 Windows 글꼴 이름이 아닙니다. 0..255로 제한되며 사용 가능한 글꼴은 게임 파일에 따라 다릅니다. 예제는 3을 사용합니다.

대상이 불러온 세계에 존재하고 삭제되지 않아야 합니다. 빈 문자열이나 없는 대상은 그리지 않습니다. 서버에서 오브젝트를 불러오는 명령이 아닙니다. 다른 플레이어나 서버는 글자를 받지 않습니다. 그래픽 창이 없으면 세계 표시를 볼 수 없으므로 진단에는 관리자 시스템 저널을 사용하세요.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 함수 `CharPrintEx`.

#### 3. Print

메시지 문자열입니다. 숫자는 CStr로 명시적으로 연결하세요. 이름과 좌표는 자동으로 치환되지 않습니다. 따옴표는 문자열 경계이며 전송되지 않습니다.

불러온 오브젝트 위에 자신만 볼 수 있는 글자를 표시합니다. 선택 대상 표시나 캐릭터 경고에 사용합니다. 캐릭터 발언이나 화면 아래 메시지와 다릅니다.

프로젝트 소스: `src/ClassicUO.Client/Game/GameActions.cs`; 함수 `Print`.




## 예제

### UO.ClientPrintEx — 1

```vb
# UO.ClientPrintEx — 1
#
# 불러온 오브젝트 위에 자신만 볼 수 있는 글자를 표시합니다. 선택 대상 표시나 캐릭터 경고에 사용합니다. 캐릭터 발언이나 화면 아래 메시지와 다릅니다.
#
# Unit: 반환값이 없습니다. 별도 줄에서 호출하세요. 결과는 True/False, serial, 수량이 아닙니다. 호출 종료가 서버 응답을 보장하지 않습니다.

SUB Main()
    # 짧은 CharPrint는 자신 머리 위에 Ready를 표시합니다. ClientPrintEx는 UO.Hex2Int(UO.GetSerial("self"))로 serial을
    # 얻고 글꼴 3을 명시합니다. 게임 모드는 켜지지 않습니다.
    # GetSerial은 16진수 문자열을 반환합니다. 숫자 0과 비교하기 전에 Hex2Int로 Integer로 바꾸세요. 문자열 "0x00000000"을 정수 0과 직접
    # 비교하지 마세요.

    UO.ClientPrintEx(UO.Hex2Int(UO.GetSerial("self")), 0x0044, 3, "Ready")
END SUB
```

**매개변수 및 실행 설명:**

- 짧은 CharPrint는 자신 머리 위에 Ready를 표시합니다. ClientPrintEx는 UO.Hex2Int(UO.GetSerial("self"))로 serial을 얻고 글꼴 3을 명시합니다. 게임 모드는 켜지지 않습니다.
- GetSerial은 16진수 문자열을 반환합니다. 숫자 0과 비교하기 전에 Hex2Int로 Integer로 바꾸세요. 문자열 "0x00000000"을 정수 0과 직접 비교하지 마세요.

### UO.ClientPrintEx — 2

```vb
# UO.ClientPrintEx — 2
#
# 불러온 오브젝트 위에 자신만 볼 수 있는 글자를 표시합니다. 선택 대상 표시나 캐릭터 경고에 사용합니다. 캐릭터 발언이나 화면 아래 메시지와 다릅니다.
#
# Unit: 반환값이 없습니다. 별도 줄에서 호출하세요. 결과는 True/False, serial, 수량이 아닙니다. 호출 종료가 서버 응답을 보장하지 않습니다.

SUB Main()
    # target은 마지막 대상 serial입니다. 0이면 이 예제에서 표시할 대상이 없습니다. Selected target은 로컬 표시일 뿐 공격하거나 서버 타깃에 응답하지
    # 않습니다.
    # GetSerial은 16진수 문자열을 반환합니다. 숫자 0과 비교하기 전에 Hex2Int로 Integer로 바꾸세요. 문자열 "0x00000000"을 정수 0과 직접
    # 비교하지 마세요.

    VAR target = UO.Hex2Int(UO.GetSerial("lasttarget"))
    IF target <> 0 THEN
        UO.ClientPrintEx(target, 0x0044, 3, "Selected target")
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- target은 마지막 대상 serial입니다. 0이면 이 예제에서 표시할 대상이 없습니다. Selected target은 로컬 표시일 뿐 공격하거나 서버 타깃에 응답하지 않습니다.
- GetSerial은 16진수 문자열을 반환합니다. 숫자 0과 비교하기 전에 Hex2Int로 Integer로 바꾸세요. 문자열 "0x00000000"을 정수 0과 직접 비교하지 마세요.

### UO.ClientPrintEx — 3

```vb
# UO.ClientPrintEx — 3
#
# 불러온 오브젝트 위에 자신만 볼 수 있는 글자를 표시합니다. 선택 대상 표시나 캐릭터 경고에 사용합니다. 캐릭터 발언이나 화면 아래 메시지와 다릅니다.
#
# Unit: 반환값이 없습니다. 별도 줄에서 호출하세요. 결과는 True/False, serial, 수량이 아닙니다. 호출 종료가 서버 응답을 보장하지 않습니다.

SUB Main()
    # ShowWeightWarning은 아래에 완전히 정의됩니다. 무게와 알려진 양수 한도를 비교하여 초과할 때만 머리 위에 경고하며 물건을 버리지 않습니다. CStr은
    # 무게를 문자열로 바꿉니다.
    # GetSerial은 16진수 문자열을 반환합니다. 숫자 0과 비교하기 전에 Hex2Int로 Integer로 바꾸세요. 문자열 "0x00000000"을 정수 0과 직접
    # 비교하지 마세요.

    ShowWeightWarning(UO.Weight(), UO.MaxWeight())
END SUB

SUB ShowWeightWarning(weight, maximum)
    IF maximum > 0 AND weight >= maximum THEN
        UO.ClientPrintEx(UO.Hex2Int(UO.GetSerial("self")), 0x0044, 3, "Too heavy: " + CStr(weight))
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- ShowWeightWarning은 아래에 완전히 정의됩니다. 무게와 알려진 양수 한도를 비교하여 초과할 때만 머리 위에 경고하며 물건을 버리지 않습니다. CStr은 무게를 문자열로 바꿉니다.
- GetSerial은 16진수 문자열을 반환합니다. 숫자 0과 비교하기 전에 Hex2Int로 Integer로 바꾸세요. 문자열 "0x00000000"을 정수 0과 직접 비교하지 마세요.

---

[ru](API-UO-ClientPrintEx) · [en](API-UO-ClientPrintEx-en) · [uk](API-UO-ClientPrintEx-uk) · [de](API-UO-ClientPrintEx-de) · [fr](API-UO-ClientPrintEx-fr) · [it](API-UO-ClientPrintEx-it) · [es](API-UO-ClientPrintEx-es) · [zh-tw](API-UO-ClientPrintEx-zh-tw) · [ja](API-UO-ClientPrintEx-ja) · [ko](API-UO-ClientPrintEx-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
