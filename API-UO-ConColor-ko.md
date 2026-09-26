# UO.ConColor

**ClassicUO / Basic IDE**

[Home](Home) · [API](Runtime-API-Alphabetical-Index) · [Journal](UO-Topic-journal)

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

이 스크립트 런타임에서 이후 시스템 메시지의 UO hue를 설정합니다.

## 정확한 구문

```text
UO.ConColor(color:Any) -> Unit
```

## 매개변수

- `color` — RGB가 아닌 UO hue입니다. 숫자 또는 16진수 문자열의 하위 16비트를 사용합니다. graphic/type이 아닙니다. 예제는 0x0044를 사용합니다.

## 반환값

Unit: 반환값이 없습니다. 별도 줄에서 호출하세요. 결과는 True/False, serial, 수량이 아닙니다. 호출 종료가 서버 응답을 보장하지 않습니다.

## 동작

- 이후 UO.ClientPrint, UO.AddToJournal, UO.AddToSystemJournal에 적용됩니다. 이전 줄의 색상, 프로필 SpeechHue, 색상 없는 UO.Print는 바꾸지 않습니다. 이전 색상 getter는 없으므로 정한 일반 hue를 변수에 저장하세요.
- [UO.Print](API-UO-Print) · [UO.CharPrint](API-UO-CharPrint) · [UO.Say](API-UO-Say) · [UO.ConColor](API-UO-ConColor)

### 내부 함수: 호출부터 결과까지

이 스크립트 런타임에서 이후 시스템 메시지의 UO hue를 설정합니다.

#### 1. ConColor

RGB가 아닌 UO hue입니다. 숫자 또는 16진수 문자열의 하위 16비트를 사용합니다. graphic/type이 아닙니다. 예제는 0x0044를 사용합니다.

이후 UO.ClientPrint, UO.AddToJournal, UO.AddToSystemJournal에 적용됩니다. 이전 줄의 색상, 프로필 SpeechHue, 색상 없는 UO.Print는 바꾸지 않습니다. 이전 색상 getter는 없으므로 정한 일반 hue를 변수에 저장하세요.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 함수 `ConColor`.

#### 2. SystemMessage

이후 UO.ClientPrint, UO.AddToJournal, UO.AddToSystemJournal에 적용됩니다. 이전 줄의 색상, 프로필 SpeechHue, 색상 없는 UO.Print는 바꾸지 않습니다. 이전 색상 getter는 없으므로 정한 일반 hue를 변수에 저장하세요.

이 스크립트 런타임의 시스템 메시지 색상을 사용합니다. 초기값은 0x0440이며 UO.ConColor로 바꿉니다. 로컬 기록이며 이름이 서버 전송을 의미하지 않습니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 함수 `SystemMessage`.




## 예제

### UO.ConColor — 1

```vb
# UO.ConColor — 1
#
# 이 스크립트 런타임에서 이후 시스템 메시지의 UO hue를 설정합니다.
#
# Unit: 반환값이 없습니다. 별도 줄에서 호출하세요. 결과는 True/False, serial, 수량이 아닙니다. 호출 종료가 서버 응답을 보장하지 않습니다.

SUB Main()
    # 0x0044가 다음 시스템 줄의 색상이 됩니다. ConColor 자체는 출력하지 않습니다.

    UO.ConColor(0x0044)
    UO.AddToSystemJournal("Notice")
END SUB
```

**매개변수 및 실행 설명:**

- 0x0044가 다음 시스템 줄의 색상이 됩니다. ConColor 자체는 출력하지 않습니다.

### UO.ConColor — 2

```vb
# UO.ConColor — 2
#
# 이 스크립트 런타임에서 이후 시스템 메시지의 UO hue를 설정합니다.
#
# Unit: 반환값이 없습니다. 별도 줄에서 호출하세요. 결과는 True/False, serial, 수량이 아닙니다. 호출 종료가 서버 응답을 보장하지 않습니다.

SUB Main()
    # 일반 Print는 0x03B2를 유지하고 AddToJournal은 0x0044를 사용합니다. 두 메시지 모두 로컬입니다.

    UO.ConColor(0x0044)
    UO.Print("Normal Print color")
    UO.AddToJournal("System color")
END SUB
```

**매개변수 및 실행 설명:**

- 일반 Print는 0x03B2를 유지하고 AddToJournal은 0x0044를 사용합니다. 두 메시지 모두 로컬입니다.

### UO.ConColor — 3

```vb
# UO.ConColor — 3
#
# 이 스크립트 런타임에서 이후 시스템 메시지의 UO hue를 설정합니다.
#
# Unit: 반환값이 없습니다. 별도 줄에서 호출하세요. 결과는 True/False, serial, 수량이 아닙니다. 호출 종료가 서버 응답을 보장하지 않습니다.

SUB Main()
    # usualHue=0x0440은 명시적으로 정한 일반 색상이지 읽어 온 이전 값이 아닙니다. TRY에서 임시로 0x0035를 쓰고 FINALLY에서 usualHue로
    # 되돌리므로 다음 줄은 일반 색상이 됩니다.

    VAR usualHue = 0x0440
    UO.ConColor(usualHue)
    TRY
        UO.ConColor(0x0035)
        UO.AddToSystemJournal("Temporary warning")
    FINALLY
        UO.ConColor(usualHue)
    END TRY
    UO.AddToSystemJournal("Normal messages again")
END SUB
```

**매개변수 및 실행 설명:**

- usualHue=0x0440은 명시적으로 정한 일반 색상이지 읽어 온 이전 값이 아닙니다. TRY에서 임시로 0x0035를 쓰고 FINALLY에서 usualHue로 되돌리므로 다음 줄은 일반 색상이 됩니다.

[Русский](API-UO-ConColor) · [English](API-UO-ConColor-en) · [Українська](API-UO-ConColor-uk) · [Deutsch](API-UO-ConColor-de) · [Français](API-UO-ConColor-fr) · [Italiano](API-UO-ConColor-it) · [Español](API-UO-ConColor-es) · [繁體中文](API-UO-ConColor-zh-tw) · [日本語](API-UO-ConColor-ja) · [한국어](API-UO-ConColor-ko)
