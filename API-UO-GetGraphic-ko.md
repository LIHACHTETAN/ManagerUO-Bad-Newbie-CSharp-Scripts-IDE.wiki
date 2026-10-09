# UO.GetGraphic

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

항목의 graphic 또는 문자의 body를 읽고 이를 16진수 텍스트로 반환합니다.

## 정확한 구문

```text
UO.GetGraphic() -> String
UO.GetGraphic(id:Integer) -> String
UO.GetGraphic(id:String) -> String
```

## 매개변수

- `id` — 특정 개체의 Serial 또는 "self", "backpack", "lasttarget" 또는 저장된 이름 AddObject와 같은 확인 가능한 별칭입니다. Graphic/type는 여기에서 전송되지 않습니다. 인수 없는 형식은 self를 사용합니다.

## 반환값

"0x0EED" 형식의 String - 그래픽 type/body 개체입니다. 이것은 고유한 ID/serial가 아닙니다. 알 수 없는 객체의 경우 bridge는 ​​"0x0000" 형식의 graphic 0를 반환합니다. 이 명령은 true/false를 반환하지 않습니다.

## 동작

- 이 명령은 클라이언트의 로컬 데이터를 읽습니다. target를 보내지 않으며 서버의 개체를 변경하지 않습니다.
- 0라는 숫자는 유효한 데이터 값일 수 있습니다. 해당 속성 값뿐만 아니라 Exists(serial)로 개체가 없는지 확인합니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. GetGraphics

항목의 graphic 또는 문자의 body를 읽고 이를 16진수 텍스트로 반환합니다. 이 명령은 클라이언트의 로컬 데이터를 읽습니다. target를 보내지 않으며 서버의 개체를 변경하지 않습니다. 숫자 0는 유효한 데이터 값일 수 있습니다. 속성 값뿐만 아니라 Exists(serial)로 객체가 없는지 확인합니다.

```csharp
public string GetGraphics() => GetGraphics(bridge.Self);
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `GetGraphics`.

#### 2. GetGraphics

`GetGraphics` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public string GetGraphics(string id) => GetGraphics(GetObject(id));
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `GetGraphics`.

#### 3. GetGraphics

`GetGraphics` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. 이 단계에서는 `GetGraphics`가 호출됩니다.

```csharp
public string GetGraphics(int id) => $"0x{bridge.GetGraphics(id):X4}";
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `GetGraphics`.

#### 4. GetGraphics

`GetGraphics` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public int GetGraphics(int id) => WithEntity(id, e => e.Graphic);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetGraphics`.

외부 명령의 결과: "0x0EED" 형식의 String - 객체의 그래픽 type/body. 이것은 고유한 ID/serial가 아닙니다. 알 수 없는 객체의 경우 bridge는 ​​"0x0000" 형식의 graphic 0를 반환합니다. 이 명령은 true/false를 반환하지 않습니다.


## 예제

### 발견한 아이템의 type를 확인하세요

```vb
# 발견한 아이템의 type를 확인하세요
#
# 항목의 graphic 또는 문자의 body를 읽고 이를 16진수 텍스트로 반환합니다.
#
# "0x0EED" 형식의 String - 그래픽 type/body 개체입니다. 이것은 고유한 ID/serial가 아닙니다. 알 수 없는 객체의 경우 bridge는
# ​​"0x0000" 형식의 graphic 0를 반환합니다. 이 명령은 true/false를 반환하지 않습니다.

SUB Main()
    # FindType는 type 골드를 받고 serial를 반환합니다.
    # GetGraphic(serial)는 "0x0EED" 텍스트를 반환합니다. 변수 item 및 graphic는 다른 의미를 갖습니다.

    # FindType는 type 골드를 받고 serial를 반환합니다.
    VAR item = UO.FindType(0x0EED, -1, 'backpack')
    IF item <> '' THEN
        VAR graphic = UO.GetGraphic(item)
        UO.Print('Graphic: ' + graphic)
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- FindType는 type 골드를 받고 serial를 반환합니다.
- GetGraphic(serial)는 "0x0EED" 텍스트를 반환합니다. 변수 item 및 graphic는 다른 의미를 갖습니다.

### body 캐릭터 읽기

```vb
# body 캐릭터 읽기
#
# 항목의 graphic 또는 문자의 body를 읽고 이를 16진수 텍스트로 반환합니다.
#
# "0x0EED" 형식의 String - 그래픽 type/body 개체입니다. 이것은 고유한 ID/serial가 아닙니다. 알 수 없는 객체의 경우 bridge는
# ​​"0x0000" 형식의 graphic 0를 반환합니다. 이 명령은 true/false를 반환하지 않습니다.

SUB Main()
    # 인수가 없는 형식은 self를 사용합니다.
    # body는 serial가 아닌 캐릭터의 외모 코드입니다.

    # 인수가 없는 형식은 self를 사용합니다.
    VAR body = UO.GetGraphic()
    UO.Print('Body graphic: ' + body)
END SUB
```

**매개변수 및 실행 설명:**

- 인수가 없는 형식은 self를 사용합니다.
- body는 serial가 아닌 캐릭터의 외모 코드입니다.

### 읽은 graphic를 새 검색에 전달

```vb
# 읽은 graphic를 새 검색에 전달
#
# 항목의 graphic 또는 문자의 body를 읽고 이를 16진수 텍스트로 반환합니다.
#
# "0x0EED" 형식의 String - 그래픽 type/body 개체입니다. 이것은 고유한 ID/serial가 아닙니다. 알 수 없는 객체의 경우 bridge는
# ​​"0x0000" 형식의 graphic 0를 반환합니다. 이 명령은 true/false를 반환하지 않습니다.

SUB Main()
    # lastobject - 샘플; graphic는 hex 문자열이며, FindType는 type로 받아들입니다.
    # -1는 모든 색상을 허용하고 backpack는 검색 영역을 지정합니다. sameType는 다시 serial입니다.

    # lastobject - 샘플; graphic는 hex 문자열이며, FindType는 type로 받아들입니다.
    VAR graphic = UO.GetGraphic('lastobject')
    VAR sameType = UO.FindType(graphic, -1, 'backpack')
    IF sameType <> '' THEN
        UO.Print('Matching serial: ' + sameType)
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- lastobject - 샘플; graphic는 hex 문자열이며, FindType는 type로 받아들입니다.
- -1는 모든 색상을 허용하고 backpack는 검색 영역을 지정합니다. sameType는 다시 serial입니다.

---

[ru](API-UO-GetGraphic) · [en](API-UO-GetGraphic-en) · [uk](API-UO-GetGraphic-uk) · [de](API-UO-GetGraphic-de) · [fr](API-UO-GetGraphic-fr) · [it](API-UO-GetGraphic-it) · [es](API-UO-GetGraphic-es) · [zh-tw](API-UO-GetGraphic-zh-tw) · [ja](API-UO-GetGraphic-ja) · [ko](API-UO-GetGraphic-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
