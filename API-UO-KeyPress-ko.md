# UO.KeyPress

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

하나 이상의 프레싱 virtual-key를 합성합니다.

## 정확한 구문

```text
UO.KeyPress(key:Integer) -> Unit
UO.KeyPress(key:Integer, count:Integer) -> Unit
UO.KeyPress(key:Integer, count:Integer, delay:Integer) -> Unit
```

## 매개변수

- `key` — Integer virtual-key Windows, byte로 축소되었습니다. 이는 문자열도 아니고 ID target도 아닙니다.
- `count` — 선택적 반복 횟수, 기본값은 1입니다. 0/negative - 누르거나 기다리지 않습니다.
- `delay` — 마지막 버튼을 포함하여 각 버튼을 누른 후 선택적으로 밀리초 동안 일시 중지합니다. 기본 105. 이 기능에 의한 추가 제한 없이 bridge.Wait에 의해 전송됩니다.

## 반환값

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- Press는 모든 양식을 KeyPress로 전달합니다. KeyPress는 count>0 사이클을 실행합니다: bridge.KeyPress(key), bridge.Wait(delay), count--. Bridge는 user32 keybd_event를 아래로/위로 보냅니다.
- 입력 포커스가 있는 개방형 그래픽 ClassicUO가 필요합니다. 그렇지 않으면 RequireGameInput에서 오류가 발생합니다. 클릭은 현재 인터페이스/매크로를 처리하며 서버 명령의 결과는 반환되지 않습니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. KeyPress

하나 이상의 프레싱 virtual-key를 합성합니다.

Press는 모든 양식을 KeyPress로 전달합니다. KeyPress는 count>0 사이클을 실행합니다: bridge.KeyPress(key), bridge.Wait(delay), count--. Bridge는 user32 keybd_event를 아래로/위로 보냅니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `KeyPress`.

#### 2. KeyPress

Press는 모든 양식을 KeyPress로 전달합니다. KeyPress는 count>0 사이클을 실행합니다: bridge.KeyPress(key), bridge.Wait(delay), count--. Bridge는 user32 keybd_event를 아래로/위로 보냅니다.

입력 포커스가 있는 개방형 그래픽 ClassicUO가 필요합니다. 그렇지 않으면 RequireGameInput에서 오류가 발생합니다. 클릭은 현재 인터페이스/매크로를 처리하며 서버 명령의 결과는 반환되지 않습니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `KeyPress`.

#### 3. KeyPress

입력 포커스가 있는 개방형 그래픽 ClassicUO가 필요합니다. 그렇지 않으면 RequireGameInput에서 오류가 발생합니다. 클릭은 현재 인터페이스/매크로를 처리하며 서버 명령의 결과는 반환되지 않습니다.

입력 포커스가 있는 개방형 그래픽 ClassicUO가 필요합니다. 그렇지 않으면 RequireGameInput에서 오류가 발생합니다. 클릭은 현재 인터페이스/매크로를 처리하며 서버 명령의 결과는 반환되지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `KeyPress`.

#### 4. RequireGameInput

입력 포커스가 있는 개방형 그래픽 ClassicUO가 필요합니다. 그렇지 않으면 RequireGameInput에서 오류가 발생합니다. 클릭은 현재 인터페이스/매크로를 처리하며 서버 명령의 결과는 반환되지 않습니다.

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `RequireGameInput`.

입력 포커스가 있는 개방형 그래픽 ClassicUO가 필요합니다. 그렇지 않으면 RequireGameInput에서 오류가 발생합니다. 클릭은 현재 인터페이스/매크로를 처리하며 서버 명령의 결과는 반환되지 않습니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 하나 이상의 프레싱 virtual-key를 합성합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 하나 이상의 프레싱 virtual-key를 합성합니다.

    # 하나 이상의 프레싱 virtual-key를 합성합니다.
    UO.KeyPress(0x70)
End Sub
```

**매개변수 및 실행 설명:**

- 하나 이상의 프레싱 virtual-key를 합성합니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 하나 이상의 프레싱 virtual-key를 합성합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # Press는 모든 양식을 KeyPress로 전달합니다. KeyPress는 count>0 사이클을 실행합니다: bridge.KeyPress(key),
    # bridge.Wait(delay), count--. Bridge는 user32 keybd_event를 아래로/위로 보냅니다.

    # Press는 모든 양식을 KeyPress로 전달합니다. KeyPress는 count>0 사이클을 실행합니다: bridge.KeyPress(key), bridge.Wait(delay), count--. Bridge는 user32 keybd_event를 아래로/위로 보냅니다.
    UO.KeyPress(0x70, 2, 250)
End Sub
```

**매개변수 및 실행 설명:**

- Press는 모든 양식을 KeyPress로 전달합니다. KeyPress는 count>0 사이클을 실행합니다: bridge.KeyPress(key), bridge.Wait(delay), count--. Bridge는 user32 keybd_event를 아래로/위로 보냅니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 하나 이상의 프레싱 virtual-key를 합성합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 입력 포커스가 있는 개방형 그래픽 ClassicUO가 필요합니다. 그렇지 않으면 RequireGameInput가 발생합니다.
    # 오류. 클릭은 현재 인터페이스/매크로를 처리하지만 서버 명령의 결과는 처리되지 않습니다.
    # 반환합니다.

    # 입력 포커스가 있는 개방형 그래픽 ClassicUO가 필요합니다. 그렇지 않으면 RequireGameInput에서 오류가 발생합니다. 클릭은 현재 인터페이스/매크로를 처리하며 서버 명령의 결과는 반환되지 않습니다.
    UO.KeyPress(0x70, 0)
    UO.Print("Zero count sends no key")
End Sub
```

**매개변수 및 실행 설명:**

- 입력 포커스가 있는 개방형 그래픽 ClassicUO가 필요합니다. 그렇지 않으면 RequireGameInput에서 오류가 발생합니다. 클릭은 현재 인터페이스/매크로를 처리하며 서버 명령의 결과는 반환되지 않습니다.

---

[ru](API-UO-KeyPress) · [en](API-UO-KeyPress-en) · [uk](API-UO-KeyPress-uk) · [de](API-UO-KeyPress-de) · [fr](API-UO-KeyPress-fr) · [it](API-UO-KeyPress-it) · [es](API-UO-KeyPress-es) · [zh-tw](API-UO-KeyPress-zh-tw) · [ja](API-UO-KeyPress-ja) · [ko](API-UO-KeyPress-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
