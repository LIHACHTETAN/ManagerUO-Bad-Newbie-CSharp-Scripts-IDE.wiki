# UO.GetPlayerStatusText

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

개체의 이름과 상태에 대한 짧은 텍스트를 생성합니다.

## 정확한 구문

```text
UO.GetPlayerStatusText(ObjID:Any) -> Any
```

## 매개변수

- `ObjID` — 특정 개체의 Serial/ID: Integer, 십진수/hex 문자열 또는 설정된 별칭 self, backpack, lasttarget, lastobject 또는 이름 AddObject. 이것은 graphic/type가 아닙니다.

## 반환값

"이름 HP/MaxHP" 형식의 String입니다. 예를 들어 "Raven 75/100"입니다. 알 수 없는 개체의 경우 일반적으로 선행 공백이 있는 " 0/0"입니다. 이것은 구조, Boolean 또는 열린 상태 검프가 아닌 텍스트입니다.

## 동작

- 업데이트를 요청하지 않고 GetName/GetHP/GetMaxHP를 읽으세요. ID 또는 HP를 얻기 위해 텍스트를 공백으로 구문 분석하지 마십시오. 이름에 공백이 포함될 수 있으므로 숫자에는 별도의 getter 명령을 사용하십시오.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ExecuteClientApiCompatibility

개체의 이름과 상태에 대한 짧은 텍스트를 생성합니다. 이 단계에서는 `GetName`, `GetHP`, `GetMaxHP`가 호출됩니다. 업데이트를 요청하지 않고 GetName/GetHP/GetMaxHP를 읽으세요. ID 또는 HP를 얻기 위해 텍스트를 공백으로 구문 분석하지 마십시오. 이름에 공백이 포함될 수 있으므로 숫자에는 별도의 getter 명령을 사용하십시오.

```csharp
case "getplayerstatustext": return new InjectionValue(bridge.GetName(Arg(0)) + " " + bridge.GetHP(Arg(0)) + "/" + bridge.GetMaxHP(Arg(0)));
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. GetName

`GetName` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. 이 단계에서는 `Get`가 호출됩니다.

```csharp
public string GetName(int id) => Invoke(() => _world.Get((uint)id)?.Name ?? string.Empty);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetName`.

#### 3. GetHP

`GetHP` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public int GetHP(int id) => WithEntity(id, e => e.Hits);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetHP`.

#### 4. GetMaxHP

`GetMaxHP` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public int GetMaxHP(int id) => WithEntity(id, e => e.HitsMax);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetMaxHP`.

외부 명령의 결과: "이름 HP/MaxHP" 형식의 String. 예를 들어 "Raven 75/100"입니다. 알 수 없는 개체의 경우 일반적으로 선행 공백이 있는 " 0/0"입니다. 이것은 구조, Boolean 또는 열린 상태 검프가 아닌 텍스트입니다.


## 예제

### 당신의 건강을 보여주세요

```vb
# 당신의 건강을 보여주세요
#
# 개체의 이름과 상태에 대한 짧은 텍스트를 생성합니다.
#
# "이름 HP/MaxHP" 형식의 String입니다. 예를 들어 "Raven 75/100"입니다. 알 수 없는 개체의 경우 일반적으로 선행 공백이 있는 " 0/0"입니다.
# 이것은 구조, Boolean 또는 열린 상태 검프가 아닌 텍스트입니다.

SUB Main()
    # ObjID=self - 현재 캐릭터.
    # Print는 저널에 완성된 텍스트를 표시합니다.

    # ObjID=self - 현재 캐릭터.
    UO.Print(UO.GetPlayerStatusText('self'))
END SUB
```

**매개변수 및 실행 설명:**

- ObjID=self - 현재 캐릭터.
- Print는 저널에 완성된 텍스트를 표시합니다.

### 표시하기 전에 대상을 확인하세요.

```vb
# 표시하기 전에 대상을 확인하세요.
#
# 개체의 이름과 상태에 대한 짧은 텍스트를 생성합니다.
#
# "이름 HP/MaxHP" 형식의 String입니다. 예를 들어 "Raven 75/100"입니다. 알 수 없는 개체의 경우 일반적으로 선행 공백이 있는 " 0/0"입니다.
# 이것은 구조, Boolean 또는 열린 상태 검프가 아닌 텍스트입니다.

SUB Main()
    # 마지막 대상의 ObjID=serial입니다.
    # Exists는 알 수 없는 개체가 0/0로 출력되는 것을 방지합니다.

    # 마지막 대상의 ObjID=serial입니다.
    VAR target = UO.GetSerial('lasttarget')
    IF UO.Exists(target) THEN
        UO.Print(UO.GetPlayerStatusText(target))
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 마지막 대상의 ObjID=serial입니다.
- Exists는 알 수 없는 개체가 0/0로 출력되는 것을 방지합니다.

### 두 장의 사진을 저장하세요

```vb
# 두 장의 사진을 저장하세요
#
# 개체의 이름과 상태에 대한 짧은 텍스트를 생성합니다.
#
# "이름 HP/MaxHP" 형식의 String입니다. 예를 들어 "Raven 75/100"입니다. 알 수 없는 개체의 경우 일반적으로 선행 공백이 있는 " 0/0"입니다.
# 이것은 구조, Boolean 또는 열린 상태 검프가 아닌 텍스트입니다.

SUB Main()
    # 500 - 판독값 사이의 밀리초입니다.
    # 캐릭터의 모든 특성을 비교하는 것이 아니라 이름/HP의 텍스트를 비교합니다.

    # 500 - 판독값 사이의 밀리초입니다.
    VAR before = UO.GetPlayerStatusText('self')
    WAIT(500)
    VAR after = UO.GetPlayerStatusText('self')
    IF before <> after THEN
        UO.Print(after)
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 500 - 판독값 사이의 밀리초입니다.
- 캐릭터의 모든 특성을 비교하는 것이 아니라 이름/HP의 텍스트를 비교합니다.

---

[ru](API-UO-GetPlayerStatusText) · [en](API-UO-GetPlayerStatusText-en) · [uk](API-UO-GetPlayerStatusText-uk) · [de](API-UO-GetPlayerStatusText-de) · [fr](API-UO-GetPlayerStatusText-fr) · [it](API-UO-GetPlayerStatusText-it) · [es](API-UO-GetPlayerStatusText-es) · [zh-tw](API-UO-GetPlayerStatusText-zh-tw) · [ja](API-UO-GetPlayerStatusText-ja) · [ko](API-UO-GetPlayerStatusText-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
