# UO.DropHere

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

지정된 아이템/스택 전체를 캐릭터의 현재 지점에 있는 지면으로 옮깁니다.

## 정확한 구문

```text
UO.DropHere(object:Any) -> Integer
```

## 매개변수

- `object` — 특정 항목/문자의 Serial: 숫자, hex/십진수 문자열, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus 또는 저장된 이름 AddObject. 이것은 type가 아닙니다. 개체를 로드해야 합니다. 진행하기 전에 Exists를 확인하시기 바랍니다.

## 반환값

Integer 1 — 클라이언트가 전송 요청을 수락했습니다. 0 - 완료되지 않았습니다. 이는 serial나 서버 확인이 아닙니다.

논리 결과입니다: 1 = TRUE, 0 = FALSE. VAR result = command(...)로 저장한 뒤 IF result = TRUE THEN 또는 IF result = 1 THEN을 사용합니다. 부정 결과는 IF result = FALSE THEN 또는 IF result = 0 THEN입니다. TRUE/FALSE에 따옴표를 쓰지 않습니다. 한 번 호출하고 결과를 저장하세요. 다시 호출하면 동작을 반복하거나 바뀐 상태를 읽을 수 있습니다.

## 동작

- 정확히 하나의 인수로 양식이 등록되었습니다. 스택의 일부에는 Drop(item,count) 또는 MoveItem를 사용합니다.
- X/Y/Z는 통화 중 캐릭터에서 가져옵니다. 사전 DragItem가 필요하지 않습니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ExecuteLegacyManualAlias

지정된 아이템/스택 전체를 캐릭터의 현재 지점에 있는 지면으로 옮깁니다. 정확히 하나의 인수로 양식이 등록되었습니다. 스택의 일부에는 Drop(item,count) 또는 MoveItem를 사용합니다. X/Y/Z는 통화 중에 캐릭터에서 가져옵니다. 이전 DragItem가 필요하지 않습니다.

```csharp
case "drophere":
                    if (arguments.Length > 0)
                        return new InjectionValue(MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, new InjectionValue("ground"), new InjectionValue(GetX()), new InjectionValue(GetY()), new InjectionValue(GetZ())));
                    return InjectionValue.False;
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteLegacyManualAlias`.

외부 명령의 결과: Integer 1 - 전송 요청이 클라이언트에 의해 승인되었습니다. 0 - 완료되지 않았습니다. 이는 serial나 서버 확인이 아닙니다.


## 예제

### 알려진 아이템 던지기

```vb
# 알려진 아이템 던지기
#
# 지정된 아이템/스택 전체를 캐릭터의 현재 지점에 있는 지면으로 옮깁니다.
#
# Integer 1 — 클라이언트가 전송 요청을 수락했습니다. 0 - 완료되지 않았습니다. 이는 serial나 서버 확인이 아닙니다.
#
# 논리 결과입니다: 1 = TRUE, 0 = FALSE. VAR result = command(...)로 저장한 뒤 IF result = TRUE THEN 또는 IF
# result = 1 THEN을 사용합니다. 부정 결과는 IF result = FALSE THEN 또는 IF result = 0 THEN입니다. TRUE/FALSE에
# 따옴표를 쓰지 않습니다. 한 번 호출하고 결과를 저장하세요. 다시 호출하면 동작을 반복하거나 바뀐 상태를 읽을 수 있습니다.

SUB Main()
    # object - serial, 실제로 교체합니다.
    # 전체 스택이 캐릭터로 전송됩니다.

    # object - serial, 실제로 교체합니다.
    VAR ok = UO.DropHere(0x40001234)
END SUB
```

**매개변수 및 실행 설명:**

- object - serial, 실제로 교체합니다.
- 전체 스택이 캐릭터로 전송됩니다.

### 저장된 이름 사용

```vb
# 저장된 이름 사용
#
# 지정된 아이템/스택 전체를 캐릭터의 현재 지점에 있는 지면으로 옮깁니다.
#
# Integer 1 — 클라이언트가 전송 요청을 수락했습니다. 0 - 완료되지 않았습니다. 이는 serial나 서버 확인이 아닙니다.
#
# 논리 결과입니다: 1 = TRUE, 0 = FALSE. VAR result = command(...)로 저장한 뒤 IF result = TRUE THEN 또는 IF
# result = 1 THEN을 사용합니다. 부정 결과는 IF result = FALSE THEN 또는 IF result = 0 THEN입니다. TRUE/FALSE에
# 따옴표를 쓰지 않습니다. 한 번 호출하고 결과를 저장하세요. 다시 호출하면 동작을 반복하거나 바뀐 상태를 읽을 수 있습니다.

SUB Main()
    # loot는 AddObject를 통해 지정됩니다.
    # Exists는 마이그레이션을 위한 서버 권한이 아닌 가용성을 확인합니다.

    # loot는 AddObject를 통해 지정됩니다.
    IF UO.Exists('loot') THEN
        VAR ok = UO.DropHere('loot')
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- loot는 AddObject를 통해 지정됩니다.
- Exists는 마이그레이션을 위한 서버 권한이 아닌 가용성을 확인합니다.

### 고객 거절 처리

```vb
# 고객 거절 처리
#
# 지정된 아이템/스택 전체를 캐릭터의 현재 지점에 있는 지면으로 옮깁니다.
#
# Integer 1 — 클라이언트가 전송 요청을 수락했습니다. 0 - 완료되지 않았습니다. 이는 serial나 서버 확인이 아닙니다.
#
# 논리 결과입니다: 1 = TRUE, 0 = FALSE. VAR result = command(...)로 저장한 뒤 IF result = TRUE THEN 또는 IF
# result = 1 THEN을 사용합니다. 부정 결과는 IF result = FALSE THEN 또는 IF result = 0 THEN입니다. TRUE/FALSE에
# 따옴표를 쓰지 않습니다. 한 번 호출하고 결과를 저장하세요. 다시 호출하면 동작을 반복하거나 바뀐 상태를 읽을 수 있습니다.

SUB Main()
    # ok — Integer 1/0.
    # 서버 결과를 확인하려면 아이템의 위치와 용기를 별도로 확인하세요.

    # ok — Integer 1/0.
    VAR ok = UO.DropHere('loot')
    IF ok = 0 THEN
        UO.Print('Drop request was not accepted')
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- ok — Integer 1/0.
- 서버 결과를 확인하려면 아이템의 위치와 용기를 별도로 확인하세요.

---

[ru](API-UO-DropHere) · [en](API-UO-DropHere-en) · [uk](API-UO-DropHere-uk) · [de](API-UO-DropHere-de) · [fr](API-UO-DropHere-fr) · [it](API-UO-DropHere-it) · [es](API-UO-DropHere-es) · [zh-tw](API-UO-DropHere-zh-tw) · [ja](API-UO-DropHere-ja) · [ko](API-UO-DropHere-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
