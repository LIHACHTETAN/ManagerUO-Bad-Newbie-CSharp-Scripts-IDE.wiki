# UO.Alarm

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

Alarm라는 단어를 로컬 syslog ClassicUO에 인쇄합니다. 스크립트에서 조건 발생에 대한 참고 사항으로 사용합니다.

## 정확한 구문

```text
UO.Alarm() -> Unit
```

## 매개변수

매개변수가 없습니다.

## 반환값

Unit - 값이 없습니다. 별도의 줄에서 실행합니다. 이는 Boolean나 사용자가 메시지를 보았다는 확인이 아닙니다.

## 동작

- 매개변수 없이 UO.Alarm() 형식만 등록됩니다. 자신만의 텍스트를 만들려면 UO.Print(text)를 사용하세요.
- 이 명령은 소리를 재생하거나 아이콘을 깜박이거나 창을 활성화하지 않습니다. 메시지는 로컬로 유지됩니다. 게임 채팅으로 전송되지 않습니다.

### 내부 기능: 실행 순서

이 엔진의 구현은 아래에 설명되어 있습니다. 내부 메소드 이름은 추가 BASIC 명령이 아닙니다.

#### 1. ExecuteClientApiCompatibility

alarm를 선택하고 SystemMessage("Alarm")를 호출합니다.

SystemMessage는 클라이언트 bridge에 문자열을 보내고 Unit를 반환합니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

사용 가능한 등록 구문을 확인하십시오. 내부 처리기가 인수를 읽을 수 있지만 Alarm(text) 형식이 등록되지 않아 호출할 수 없습니다.


## 예제

### 일지에 표시해 두세요

```vb
# 일지에 표시해 두세요
#
# Alarm라는 단어를 로컬 syslog ClassicUO에 인쇄합니다. 스크립트에서 조건 발생에 대한 참고 사항으로 사용합니다.
#
# Unit - 값이 없습니다. 별도의 줄에서 실행합니다. 이는 Boolean나 사용자가 메시지를 보았다는 확인이 아닙니다.

SUB Main()
    # 매개변수가 없습니다. 시스템 로그에 Alarm라는 단어가 나타납니다.

    # 매개변수가 없습니다. 시스템 로그에 Alarm라는 단어가 나타납니다.
    UO.Alarm()
END SUB
```

**매개변수 및 실행 설명:**

- 매개변수가 없습니다. 시스템 로그에 Alarm라는 단어가 나타납니다.

### 체력이 낮을 때 경고

```vb
# 체력이 낮을 때 경고
#
# Alarm라는 단어를 로컬 syslog ClassicUO에 인쇄합니다. 스크립트에서 조건 발생에 대한 참고 사항으로 사용합니다.
#
# Unit - 값이 없습니다. 별도의 줄에서 실행합니다. 이는 Boolean나 사용자가 메시지를 보았다는 확인이 아닙니다.

SUB Main()
    # Alarm에는 텍스트 매개변수가 없습니다. Life는 숫자 HP를 반환합니다. Print는 이유에 대한 명확한 설명을 추가합니다.

    # 캐릭터의 현재 체력을 임계값 30 HP와 비교합니다.
    IF UO.Life() < 30 THEN
        UO.Alarm()
        UO.Print("Health is below 30")
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- Alarm에는 텍스트 매개변수가 없습니다. Life는 숫자 HP를 반환합니다. Print는 이유에 대한 명확한 설명을 추가합니다.

### 검색결과 표시

```vb
# 검색결과 표시
#
# Alarm라는 단어를 로컬 syslog ClassicUO에 인쇄합니다. 스크립트에서 조건 발생에 대한 참고 사항으로 사용합니다.
#
# Unit - 값이 없습니다. 별도의 줄에서 실행합니다. 이는 Boolean나 사용자가 메시지를 보았다는 확인이 아닙니다.

SUB Main()
    # 0x0EED - 골드 타입, -1 - 모든 색상, backpack - 백팩. Alarm는 serial가 발견된 경우에만 호출됩니다. 그러한 호출을 지체 없이 루프에 넣지
    # 마십시오.

    # 0x0EED - 골드 타입, -1 - 모든 색상, backpack - 백팩. Alarm는 serial가 발견된 경우에만 호출됩니다. 그러한 호출을 지체 없이 루프에 넣지 마십시오.
    VAR item = UO.FindType(0x0EED, -1, "backpack")
    IF item <> "" THEN
        UO.Alarm()
        UO.Print("Gold stack found: " + CStr(item))
    ELSE
        UO.Print("No gold stack in the loaded backpack")
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 0x0EED - 골드 타입, -1 - 모든 색상, backpack - 백팩. Alarm는 serial가 발견된 경우에만 호출됩니다. 그러한 호출을 지체 없이 루프에 넣지 마십시오.

---

[ru](API-UO-Alarm) · [en](API-UO-Alarm-en) · [uk](API-UO-Alarm-uk) · [de](API-UO-Alarm-de) · [fr](API-UO-Alarm-fr) · [it](API-UO-Alarm-it) · [es](API-UO-Alarm-es) · [zh-tw](API-UO-Alarm-zh-tw) · [ja](API-UO-Alarm-ja) · [ko](API-UO-Alarm-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
