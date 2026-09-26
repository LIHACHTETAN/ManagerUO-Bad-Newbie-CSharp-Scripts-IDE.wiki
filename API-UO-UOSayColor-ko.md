# UO.UOSayColor

**ClassicUO / Basic IDE**

[Home](Home) · [API](Runtime-API-Alphabetical-Index) · [Journal](UO-Topic-journal)

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

캐릭터의 일반 발언을 서버로 보냅니다. 은행원에게 요청하거나 펫에 명령할 때 사용할 수 있습니다.

## 정확한 구문

```text
UO.UOSayColor(Text:Any, Color:Any) -> Unit
```

## 매개변수

- `Text` — 메시지 문자열입니다. 숫자는 CStr로 명시적으로 연결하세요. 이름과 좌표는 자동으로 치환되지 않습니다. 따옴표는 문자열 경계이며 전송되지 않습니다.
- `Color` — RGB가 아닌 UO hue입니다. 숫자 또는 16진수 문자열의 하위 16비트를 사용합니다. graphic/type이 아닙니다. 예제는 0x0044를 사용합니다. 프로토콜 2.0.0 이상은 Unicode 발언, 이전 버전은 ASCII 발언을 사용합니다. SayU는 구형 프로토콜에 Unicode를 강제하지 않습니다. 색상을 생략하면 프로필 SpeechHue를 쓰며 UO.UOSayColor의 0xFFFF도 이를 선택합니다. 텍스트를 스크립트 코드로 실행하지 않습니다.

## 반환값

Unit: 반환값이 없습니다. 별도 줄에서 호출하세요. 결과는 True/False, serial, 수량이 아닙니다. 호출 종료가 서버 응답을 보장하지 않습니다.

## 동작

- 접속된 캐릭터가 필요합니다. Basic 명령 접두사를 해석하지 않고 일반 발언으로 전송합니다. bank와 Shadow follow me는 서버 문구 예제이므로 서버와 펫 이름에 맞게 바꾸세요. 거리, 권한, NPC 반응은 서버가 결정합니다. gump를 기다리거나 동작을 보장하지 않습니다.
- 프로토콜 2.0.0 이상은 Unicode 발언, 이전 버전은 ASCII 발언을 사용합니다. SayU는 구형 프로토콜에 Unicode를 강제하지 않습니다. 색상을 생략하면 프로필 SpeechHue를 쓰며 UO.UOSayColor의 0xFFFF도 이를 선택합니다. 텍스트를 스크립트 코드로 실행하지 않습니다.
- [UO.Print](API-UO-Print) · [UO.CharPrint](API-UO-CharPrint) · [UO.Say](API-UO-Say) · [UO.ConColor](API-UO-ConColor)

### 내부 함수: 호출부터 결과까지

접속된 캐릭터가 필요합니다. Basic 명령 접두사를 해석하지 않고 일반 발언으로 전송합니다. bank와 Shadow follow me는 서버 문구 예제이므로 서버와 펫 이름에 맞게 바꾸세요. 거리, 권한, NPC 반응은 서버가 결정합니다. gump를 기다리거나 동작을 보장하지 않습니다.

#### 1. ExecuteClientApiCompatibility

메시지 문자열입니다. 숫자는 CStr로 명시적으로 연결하세요. 이름과 좌표는 자동으로 치환되지 않습니다. 따옴표는 문자열 경계이며 전송되지 않습니다.

Unit: 반환값이 없습니다. 별도 줄에서 호출하세요. 결과는 True/False, serial, 수량이 아닙니다. 호출 종료가 서버 응답을 보장하지 않습니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 함수 `ExecuteClientApiCompatibility`.

#### 2. Say

캐릭터의 일반 발언을 서버로 보냅니다. 은행원에게 요청하거나 펫에 명령할 때 사용할 수 있습니다.

접속된 캐릭터가 필요합니다. Basic 명령 접두사를 해석하지 않고 일반 발언으로 전송합니다. bank와 Shadow follow me는 서버 문구 예제이므로 서버와 펫 이름에 맞게 바꾸세요. 거리, 권한, NPC 반응은 서버가 결정합니다. gump를 기다리거나 동작을 보장하지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 함수 `Say`.

#### 3. Say

RGB가 아닌 UO hue입니다. 숫자 또는 16진수 문자열의 하위 16비트를 사용합니다. graphic/type이 아닙니다. 예제는 0x0044를 사용합니다.

프로토콜 2.0.0 이상은 Unicode 발언, 이전 버전은 ASCII 발언을 사용합니다. SayU는 구형 프로토콜에 Unicode를 강제하지 않습니다. 색상을 생략하면 프로필 SpeechHue를 쓰며 UO.UOSayColor의 0xFFFF도 이를 선택합니다. 텍스트를 스크립트 코드로 실행하지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/GameActions.cs`; 함수 `Say`.




## 예제

### 은행원에게 요청

```vb
# 은행원에게 요청
#
# 캐릭터의 일반 발언을 서버로 보냅니다. 은행원에게 요청하거나 펫에 명령할 때 사용할 수 있습니다.
#
# Unit: 반환값이 없습니다. 별도 줄에서 호출하세요. 결과는 True/False, serial, 수량이 아닙니다. 호출 종료가 서버 응답을 보장하지 않습니다.

SUB Main()
    # 전송 전에 Connected를 확인합니다. bank는 발언 문자열이지 API 이름이 아닙니다. 보통 가까이에 알맞은 NPC가 필요하며 서버에 맞게 문구를 바꾸세요.

    IF UO.Connected() THEN
        UO.UOSayColor("bank", 0x0044)
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 전송 전에 Connected를 확인합니다. bank는 발언 문자열이지 API 이름이 아닙니다. 보통 가까이에 알맞은 NPC가 필요하며 서버에 맞게 문구를 바꾸세요.

### 이름으로 펫에 명령

```vb
# 이름으로 펫에 명령
#
# 캐릭터의 일반 발언을 서버로 보냅니다. 은행원에게 요청하거나 펫에 명령할 때 사용할 수 있습니다.
#
# Unit: 반환값이 없습니다. 별도 줄에서 호출하세요. 결과는 True/False, serial, 수량이 아닙니다. 호출 종료가 서버 응답을 보장하지 않습니다.

SUB Main()
    # petName은 펫 이름이며 예제에서는 Shadow입니다. Shadow follow me를 만들어 펫이 자신을 따라오도록 명령합니다. UO.Follow는 자신의 캐릭터를
    # 움직이는 별도 기능입니다.

    VAR petName = "Shadow"
    IF UO.Connected() THEN
        UO.UOSayColor(petName + " follow me", 0x0044)
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- petName은 펫 이름이며 예제에서는 Shadow입니다. Shadow follow me를 만들어 펫이 자신을 따라오도록 명령합니다. UO.Follow는 자신의 캐릭터를 움직이는 별도 기능입니다.

### 무게 초과 시에만 은행 요청

```vb
# 무게 초과 시에만 은행 요청
#
# 캐릭터의 일반 발언을 서버로 보냅니다. 은행원에게 요청하거나 펫에 명령할 때 사용할 수 있습니다.
#
# Unit: 반환값이 없습니다. 별도 줄에서 호출하세요. 결과는 True/False, serial, 수량이 아닙니다. 호출 종료가 서버 응답을 보장하지 않습니다.

SUB Main()
    # RequestBankIfHeavy는 연결과 알려진 양수 무게 한도를 확인합니다. 초과 시에만 bank를 보내고 요청 전송을 뜻하는 1, 그 외에는 0을 반환합니다. 이
    # 결과는 발언 명령이 아니라 보조 함수의 결과입니다.

    RETURN RequestBankIfHeavy()
END SUB

SUB RequestBankIfHeavy()
    IF NOT UO.Connected() THEN
        RETURN 0
    END IF
    VAR maximum = UO.MaxWeight()
    IF maximum <= 0 OR UO.Weight() < maximum THEN
        RETURN 0
    END IF
    UO.UOSayColor("bank", 0x0044)
    RETURN 1
END SUB
```

**매개변수 및 실행 설명:**

- RequestBankIfHeavy는 연결과 알려진 양수 무게 한도를 확인합니다. 초과 시에만 bank를 보내고 요청 전송을 뜻하는 1, 그 외에는 0을 반환합니다. 이 결과는 발언 명령이 아니라 보조 함수의 결과입니다.

[Русский](API-UO-UOSayColor) · [English](API-UO-UOSayColor-en) · [Українська](API-UO-UOSayColor-uk) · [Deutsch](API-UO-UOSayColor-de) · [Français](API-UO-UOSayColor-fr) · [Italiano](API-UO-UOSayColor-it) · [Español](API-UO-UOSayColor-es) · [繁體中文](API-UO-UOSayColor-zh-tw) · [日本語](API-UO-UOSayColor-ja) · [한국어](API-UO-UOSayColor-ko)
