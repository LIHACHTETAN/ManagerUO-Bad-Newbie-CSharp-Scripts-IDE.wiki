# UO.AddToSystemJournalEx

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

요청한 서식을 대략 반영해 게임 창과 저널에 로컬 줄을 출력합니다. 스크립트 진단 메시지를 구분할 때 사용합니다.

## 정확한 구문

```text
UO.AddToSystemJournalEx(Text:Any, TextColor:Any, BGColor:Any, FontSize:Any, FontName:Any) -> Unit
```

## 매개변수

- `Text` — 메시지 문자열입니다. 숫자는 CStr로 명시적으로 연결하세요. 이름과 좌표는 자동으로 치환되지 않습니다. 따옴표는 문자열 경계이며 전송되지 않습니다.
- `TextColor` — 글자 RGB는 0xRRGGBB 형식이며 UO hue가 아닙니다. 알파는 무시합니다. 0xFF8800은 주황색이며 가장 가까운 UO 팔레트 색상을 고릅니다.
- `BGColor` — 음수는 기본 배경, 그 외에는 RGB 0xRRGGBB입니다. 배경 요청은 IDE 출력에 기록되지만 게임 글자 뒤에 별도의 색상 사각형을 그리지 않습니다.
- `FontSize` — 요청 포인트 크기입니다. <= 0은 10으로 바꾼 뒤 4..72로 제한합니다. 게임 글꼴 번호는 정수 나눗셈 (크기 + 1) / 3으로 계산하며 정확한 데스크톱 포인트 크기가 아닙니다.
- `FontName` — IDE 서식 정보에 기록할 글꼴 이름입니다. 앞뒤 공백을 제거하고 비어 있으면 Consolas를 사용합니다. 임의의 Windows 글꼴을 게임 창에 불러오지 않습니다.

## 반환값

Unit: 반환값이 없습니다. 별도 줄에서 호출하세요. 결과는 True/False, serial, 수량이 아닙니다. 호출 종료가 서버 응답을 보장하지 않습니다.

## 동작

- Text, TextColor, BGColor, FontSize, FontName 다섯 인수는 필수입니다. 글자는 로컬이며 IDE는 요청 서식도 보관합니다. 배경과 글꼴 이름은 서식 정보이지 정확한 표시 보장이 아닙니다. ConColor는 명시한 RGB를 바꾸지 않습니다.
- 게임 창 왼쪽 아래와 로컬 저널에 표시되며 IDE 출력에도 복사됩니다. 관리자 통합 저널에서 스크립트 메시지(script)를 켜면 게임 창 없이도 볼 수 있습니다. 서버 시스템 메시지 필터(system)는 이 항목들을 선택하지 않습니다. 발언 패킷은 보내지 않습니다. 머리 위 텍스트에는 UO.CharPrint를 사용하세요.
- [UO.Print](API-UO-Print-ko) · [UO.CharPrint](API-UO-CharPrint-ko) · [UO.ClientPrintEx](API-UO-ClientPrintEx-ko) · [UO.AddToSystemJournalEx](API-UO-AddToSystemJournalEx-ko)

### 내부 함수: 호출부터 결과까지

요청한 서식을 대략 반영해 게임 창과 저널에 로컬 줄을 출력합니다. 스크립트 진단 메시지를 구분할 때 사용합니다.

#### 1. ExecuteClientApiCompatibility

Text, TextColor, BGColor, FontSize, FontName 다섯 인수는 필수입니다. 글자는 로컬이며 IDE는 요청 서식도 보관합니다. 배경과 글꼴 이름은 서식 정보이지 정확한 표시 보장이 아닙니다. ConColor는 명시한 RGB를 바꾸지 않습니다.

Unit: 반환값이 없습니다. 별도 줄에서 호출하세요. 결과는 True/False, serial, 수량이 아닙니다. 호출 종료가 서버 응답을 보장하지 않습니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 함수 `ExecuteClientApiCompatibility`.

#### 2. PrintFormattedJournal

글자 RGB는 0xRRGGBB 형식이며 UO hue가 아닙니다. 알파는 무시합니다. 0xFF8800은 주황색이며 가장 가까운 UO 팔레트 색상을 고릅니다. 음수는 기본 배경, 그 외에는 RGB 0xRRGGBB입니다. 배경 요청은 IDE 출력에 기록되지만 게임 글자 뒤에 별도의 색상 사각형을 그리지 않습니다. 요청 포인트 크기입니다. <= 0은 10으로 바꾼 뒤 4..72로 제한합니다. 게임 글꼴 번호는 정수 나눗셈 (크기 + 1) / 3으로 계산하며 정확한 데스크톱 포인트 크기가 아닙니다. IDE 서식 정보에 기록할 글꼴 이름입니다. 앞뒤 공백을 제거하고 비어 있으면 Consolas를 사용합니다. 임의의 Windows 글꼴을 게임 창에 불러오지 않습니다.

Text, TextColor, BGColor, FontSize, FontName 다섯 인수는 필수입니다. 글자는 로컬이며 IDE는 요청 서식도 보관합니다. 배경과 글꼴 이름은 서식 정보이지 정확한 표시 보장이 아닙니다. ConColor는 명시한 RGB를 바꾸지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 함수 `PrintFormattedJournal`.

#### 3. Print

메시지 문자열입니다. 숫자는 CStr로 명시적으로 연결하세요. 이름과 좌표는 자동으로 치환되지 않습니다. 따옴표는 문자열 경계이며 전송되지 않습니다.

요청한 서식을 대략 반영해 게임 창과 저널에 로컬 줄을 출력합니다. 스크립트 진단 메시지를 구분할 때 사용합니다.

프로젝트 소스: `src/ClassicUO.Client/Game/GameActions.cs`; 함수 `Print`.




## 예제

### UO.AddToSystemJournalEx — 1

```vb
# UO.AddToSystemJournalEx — 1
#
# 요청한 서식을 대략 반영해 게임 창과 저널에 로컬 줄을 출력합니다. 스크립트 진단 메시지를 구분할 때 사용합니다.
#
# Unit: 반환값이 없습니다. 별도 줄에서 호출하세요. 결과는 True/False, serial, 수량이 아닙니다. 호출 종료가 서버 응답을 보장하지 않습니다.

SUB Main()
    # 주황색, 기본 배경 -1, 크기 12는 UO 글꼴 4에 대응합니다. Consolas는 IDE 정보에 기록됩니다. 팔레트 때문에 정확한 RGB와 다를 수 있습니다.

    UO.AddToSystemJournalEx("Route started", 0xFF8800, -1, 12, "Consolas")
END SUB
```

**매개변수 및 실행 설명:**

- 주황색, 기본 배경 -1, 크기 12는 UO 글꼴 4에 대응합니다. Consolas는 IDE 정보에 기록됩니다. 팔레트 때문에 정확한 RGB와 다를 수 있습니다.

### UO.AddToSystemJournalEx — 2

```vb
# UO.AddToSystemJournalEx — 2
#
# 요청한 서식을 대략 반영해 게임 창과 저널에 로컬 줄을 출력합니다. 스크립트 진단 메시지를 구분할 때 사용합니다.
#
# Unit: 반환값이 없습니다. 별도 줄에서 호출하세요. 결과는 True/False, serial, 수량이 아닙니다. 호출 종료가 서버 응답을 보장하지 않습니다.

SUB Main()
    # BGColor 0x112233은 IDE에 배경 요청을 기록합니다. FontSize=0은 10, 빈 FontName은 Consolas가 됩니다. 이 값으로 게임 배경을
    # 칠하지 않습니다.

    UO.AddToSystemJournalEx("Formatting details", 0x33AAFF, 0x112233, 0, "")
END SUB
```

**매개변수 및 실행 설명:**

- BGColor 0x112233은 IDE에 배경 요청을 기록합니다. FontSize=0은 10, 빈 FontName은 Consolas가 됩니다. 이 값으로 게임 배경을 칠하지 않습니다.

### UO.AddToSystemJournalEx — 3

```vb
# UO.AddToSystemJournalEx — 3
#
# 요청한 서식을 대략 반영해 게임 창과 저널에 로컬 줄을 출력합니다. 스크립트 진단 메시지를 구분할 때 사용합니다.
#
# Unit: 반환값이 없습니다. 별도 줄에서 호출하세요. 결과는 True/False, serial, 수량이 아닙니다. 호출 종료가 서버 응답을 보장하지 않습니다.

SUB Main()
    # ReportCount는 완전히 선언됩니다. 개수가 변할 때만 증가를 녹색, 감소를 빨간색으로 출력합니다. 다음 비교를 위해 새 개수를 반환하며 이는
    # AddToSystemJournalEx가 아닌 ReportCount의 반환값입니다.

    VAR previous = 10
    previous = ReportCount(previous, 12)
END SUB

SUB ReportCount(previous, current)
    IF previous <> current THEN
        VAR textColor = 0xCC3333
        IF current > previous THEN
            textColor = 0x33AA66
        END IF
        UO.AddToSystemJournalEx("Count: " + CStr(current), textColor, -1, 10, "Consolas")
    END IF
    RETURN current
END SUB
```

**매개변수 및 실행 설명:**

- ReportCount는 완전히 선언됩니다. 개수가 변할 때만 증가를 녹색, 감소를 빨간색으로 출력합니다. 다음 비교를 위해 새 개수를 반환하며 이는 AddToSystemJournalEx가 아닌 ReportCount의 반환값입니다.

---

[ru](API-UO-AddToSystemJournalEx) · [en](API-UO-AddToSystemJournalEx-en) · [uk](API-UO-AddToSystemJournalEx-uk) · [de](API-UO-AddToSystemJournalEx-de) · [fr](API-UO-AddToSystemJournalEx-fr) · [it](API-UO-AddToSystemJournalEx-it) · [es](API-UO-AddToSystemJournalEx-es) · [zh-tw](API-UO-AddToSystemJournalEx-zh-tw) · [ja](API-UO-AddToSystemJournalEx-ja) · [ko](API-UO-AddToSystemJournalEx-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
