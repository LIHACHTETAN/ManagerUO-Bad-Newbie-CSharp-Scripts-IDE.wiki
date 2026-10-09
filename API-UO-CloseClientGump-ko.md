# UO.CloseClientGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

ServerSerial가 전달된 ID와 일치하는 로컬 서버 gump를 제거합니다.

## 정확한 구문

```text
UO.CloseClientGump(ID:Any) -> Unit
```

## 매개변수

- `ID` — Integer/숫자 ID gump를 ServerSerial와 비교합니다. 이것은 목록 인덱스도 아니고 local serial도 아닙니다.

## 반환값

Unit - 반환 값이 없습니다.

## 동작

- ServerGumpsUnsafe를 반복하고 모든 일치 항목의 스냅샷을 찍은 다음 Dispose를 호출합니다. 0 버튼이나 양식 결과를 서버로 보내지 않습니다. 일치하는 항목이 없으면 아무것도 변경되지 않습니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ExecuteClientApiCompatibility

ServerSerial가 전달된 ID와 일치하는 로컬 서버 gump를 제거합니다. 이 단계에서는 `CloseClientGump`가 호출됩니다. ServerGumpsUnsafe를 반복하고 모든 일치 항목의 스냅샷을 찍은 다음 Dispose를 호출합니다. 0 버튼이나 양식 결과를 서버로 보내지 않습니다. 일치하는 항목이 없으면 아무것도 변경되지 않습니다.

```csharp
case "closeclientgump": bridge.CloseClientGump(Arg(0)); return InjectionValue.Unit;
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. CloseClientGump

`CloseClientGump` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public void CloseClientGump(int id) => Invoke(() =>
        {
            foreach (Gump gump in ServerGumpsUnsafe().Where(gump => gump.ServerSerial == (uint)id).ToArray())
                gump.Dispose();
        });
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `CloseClientGump`.

외부 명령의 결과: Unit - 반환 값이 없습니다.


## 예제

### ID로 첫 번째 gump를 닫습니다.

```vb
# ID로 첫 번째 gump를 닫습니다.
#
# ServerSerial가 전달된 ID와 일치하는 로컬 서버 gump를 제거합니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # GetGumpID는 server ID를 제공합니다. CloseClientGump는 일치하는 로컬 창을 삭제합니다.

    # GetGumpID는 server ID를 제공합니다. CloseClientGump는 일치하는 로컬 창을 삭제합니다.
    IF UO.GetGumpsCount() > 0 THEN
        VAR id = UO.GetGumpID(0)
        UO.CloseClientGump(id)
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- GetGumpID는 server ID를 제공합니다. CloseClientGump는 일치하는 로컬 창을 삭제합니다.

### 변수의 ID

```vb
# 변수의 ID
#
# ServerSerial가 전달된 ID와 일치하는 로컬 서버 gump를 제거합니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # 원하는 서버 gump의 ID를 지정하십시오. 일치하는 항목이 허용되지 않습니다.

    # 원하는 서버 gump의 ID를 지정하십시오. 일치하는 항목이 허용되지 않습니다.
    VAR id = 0x12345678
    UO.CloseClientGump(id)
END SUB
```

**매개변수 및 실행 설명:**

- 원하는 서버 gump의 ID를 지정하십시오. 일치하는 항목이 허용되지 않습니다.

### 재폐쇄

```vb
# 재폐쇄
#
# ServerSerial가 전달된 ID와 일치하는 로컬 서버 gump를 제거합니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # 첫 번째 Dispose 이후 두 번째 닫기는 일반적으로 더 이상 창을 찾지 않습니다.

    # 첫 번째 Dispose 이후 두 번째 닫기는 일반적으로 더 이상 창을 찾지 않습니다.
    VAR id = UO.GetGumpID(0)
    IF id <> 0 THEN
        UO.CloseClientGump(id)
        UO.CloseClientGump(id)
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 첫 번째 Dispose 이후 두 번째 닫기는 일반적으로 더 이상 창을 찾지 않습니다.

---

[ru](API-UO-CloseClientGump) · [en](API-UO-CloseClientGump-en) · [uk](API-UO-CloseClientGump-uk) · [de](API-UO-CloseClientGump-de) · [fr](API-UO-CloseClientGump-fr) · [it](API-UO-CloseClientGump-it) · [es](API-UO-CloseClientGump-es) · [zh-tw](API-UO-CloseClientGump-zh-tw) · [ja](API-UO-CloseClientGump-ja) · [ko](API-UO-CloseClientGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
