# UO.Grab

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

지정된/수신 컨테이너로 항목을 전송하거나 항목 선택을 엽니다.

## 정확한 구문

```text
UO.Grab() -> Integer
UO.Grab(Count:Any, ObjID:Any) -> Any
UO.Grab(amount:Any, item:Any, container:Any) -> Integer
UO.Grab(amount:Any, item:Any, container:Any, timeout:Any) -> Integer
UO.Grab(amount:Integer, id:Integer) -> Integer
UO.Grab(amount:Integer, id:String) -> Integer
UO.Grab(amount:String, id:String) -> Integer
UO.Grab(id:Any) -> Integer
```

## 매개변수

- `id` — Serial/아이템 별칭. 인수가 없으면 대화형 선택이 시작됩니다. 하나의 인수를 사용하면 이 항목의 정확히 1 단위가 사용됩니다.
- `item` — Serial/아이템 별칭. 인수가 없으면 대화형 선택이 시작됩니다. 하나의 인수를 사용하면 이 항목의 정확히 1 단위가 사용됩니다.
- `ObjID` — Serial/아이템 별칭. 인수가 없으면 대화형 선택이 시작됩니다. 하나의 인수를 사용하면 이 항목의 정확히 1 단위가 사용됩니다.
- `amount` — 2..4 형식에서 수량은 첫 번째 인수이고 그 다음은 item입니다. 0는 MoveItem의 규칙에 따른 전체 스택을 의미합니다. Grab(item) 형식으로 순서를 변경하지 마세요.
- `Count` — 2..4 형식에서 수량은 첫 번째 인수이고 그 다음은 item입니다. 0는 MoveItem의 규칙에 따른 전체 스택을 의미합니다. Grab(item) 형식으로 순서를 변경하지 마세요.
- `container` — 양식 3/4에만 해당: 명시적 할당. 그것이 없으면 - state.ReceivingContainer, >0인 경우, 그렇지 않은 경우 backpack. 목적지의 self/my/backpack 라인은 배낭을 의미합니다. ground - 접지.
- `timeout` — 4 형식(밀리초)만 가능합니다. 확인을 기다리는 동안 CompactMoveItem로 전송되었습니다. 좌표 ground는 self, 컨테이너 - 0xFFFF/0xFFFF/0에서 가져옵니다.

## 반환값

Integer Boolean: 1 - 대화형 선택이 허용되거나 선택한 양식에 따라 전송이 허용/확인됩니다. 0 - 실패/적합한 항목 없음. 인수가 없다는 결과가 항목이 이미 전송되었음을 의미하지는 않습니다.

## 동작

- CompactGrab는 역사적 형식 Grab(item)=1 단위를 유지합니다. timeout가 없는 양식은 확인 대기를 강제하지 않고 CompactMoveItem를 사용합니다. timeout가 있는 형식은 wait=true를 지정합니다.
- Serial 0는 즉시 0를 제공합니다. 해결되지 않은/부적절한 개체는 MoveItem를 통해 추가로 확인됩니다. 서버 규칙, stack amount 및 현재 컨테이너가 결과에 영향을 미칩니다. 3개/4개 인수는 drop 좌표가 아닙니다.
- amount<=0은 전체 묶음을 요청합니다. timeout 형식의 음수는 0이 되지만 로컬 상태를 최소 한 번 확인하며 확인 사이에는 10 ms 기다립니다. 일부 이동은 원래 수량 감소, 전체 이동은 목적지와 지면 X/Y/Z를 확인합니다. 새로 대응된 프로토콜 확인이 아닌 세계 상태 관찰이므로 이미 맞는 상태라면 즉시 성공할 수 있습니다. 요청을 보냈어도 timeout이면 0을 반환합니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. CompactGrab

지정된/수신 컨테이너로 항목을 전송하거나 항목 선택을 엽니다.

CompactGrab는 역사적 형식 Grab(item)=1 단위를 유지합니다. timeout가 없는 양식은 확인 대기를 강제하지 않고 CompactMoveItem를 사용합니다. timeout가 있는 형식은 wait=true를 지정합니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `CompactGrab`.

#### 2. CompactMoveItem

CompactGrab는 역사적 형식 Grab(item)=1 단위를 유지합니다. timeout가 없는 양식은 확인 대기를 강제하지 않고 CompactMoveItem를 사용합니다. timeout가 있는 형식은 wait=true를 지정합니다.

Serial 0는 즉시 0를 제공합니다. 해결되지 않은/부적절한 개체는 MoveItem를 통해 추가로 확인됩니다. 서버 규칙, stack amount 및 현재 컨테이너가 결과에 영향을 미칩니다. 3개/4개 인수는 drop 좌표가 아닙니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `CompactMoveItem`.

#### 3. RequestInteractiveGrabTarget

Serial 0는 즉시 0를 제공합니다. 해결되지 않은/부적절한 개체는 MoveItem를 통해 추가로 확인됩니다. 서버 규칙, stack amount 및 현재 컨테이너가 결과에 영향을 미칩니다. 3개/4개 인수는 drop 좌표가 아닙니다.

Integer Boolean: 1 - 대화형 선택이 허용되거나 선택한 양식에 따라 전송이 허용/확인됩니다. 0 - 실패/적합한 항목 없음. 인수가 없다는 결과가 항목이 이미 전송되었음을 의미하지는 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `RequestInteractiveGrabTarget`.

#### 4. WaitForMoveConfirmation

amount<=0은 전체 묶음을 요청합니다. timeout 형식의 음수는 0이 되지만 로컬 상태를 최소 한 번 확인하며 확인 사이에는 10 ms 기다립니다. 일부 이동은 원래 수량 감소, 전체 이동은 목적지와 지면 X/Y/Z를 확인합니다. 새로 대응된 프로토콜 확인이 아닌 세계 상태 관찰이므로 이미 맞는 상태라면 즉시 성공할 수 있습니다. 요청을 보냈어도 timeout이면 0을 반환합니다.

amount<=0은 전체 묶음을 요청합니다. timeout 형식의 음수는 0이 되지만 로컬 상태를 최소 한 번 확인하며 확인 사이에는 10 ms 기다립니다. 일부 이동은 원래 수량 감소, 전체 이동은 목적지와 지면 X/Y/Z를 확인합니다. 새로 대응된 프로토콜 확인이 아닌 세계 상태 관찰이므로 이미 맞는 상태라면 즉시 성공할 수 있습니다. 요청을 보냈어도 timeout이면 0을 반환합니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `WaitForMoveConfirmation`.

Serial 0는 즉시 0를 제공합니다. 해결되지 않은/부적절한 개체는 MoveItem를 통해 추가로 확인됩니다. 서버 규칙, stack amount 및 현재 컨테이너가 결과에 영향을 미칩니다. 3개/4개 인수는 drop 좌표가 아닙니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 지정된/수신 컨테이너로 항목을 전송하거나 항목 선택을 엽니다.
#
# Integer Boolean: 1 - 대화형 선택이 허용되거나 다음에 따라 전송이 허용/확인됩니다.
# 선택된 형태; 0 - 실패/적합한 항목 없음. 결론이 나지 않은 결과는 의미가 없습니다.
# 해당 항목이 이미 전송되었음을 나타냅니다.

Sub Main()
    # 지정된/수신 컨테이너로 항목을 전송하거나 항목 선택을 엽니다.

    # 지정된/수신 컨테이너로 항목을 전송하거나 항목 선택을 엽니다.
    Dim accepted = UO.Grab()
    UO.Print(accepted)
End Sub
```

**매개변수 및 실행 설명:**

- 지정된/수신 컨테이너로 항목을 전송하거나 항목 선택을 엽니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 지정된/수신 컨테이너로 항목을 전송하거나 항목 선택을 엽니다.
#
# Integer Boolean: 1 - 대화형 선택이 허용되거나 다음에 따라 전송이 허용/확인됩니다.
# 선택된 형태; 0 - 실패/적합한 항목 없음. 결론이 나지 않은 결과는 의미가 없습니다.
# 해당 항목이 이미 전송되었음을 나타냅니다.

Sub Main()
    # CompactGrab는 역사적 형식 Grab(item)=1 단위를 유지합니다. timeout를 사용하지 않는 양식
    # 강제로 확인을 기다리지 않고 CompactMoveItem; timeout 형식은 wait=true를 지정합니다.

    # CompactGrab는 역사적 형식 Grab(item)=1 단위를 유지합니다. timeout가 없는 양식은 확인 대기를 강제하지 않고 CompactMoveItem를 사용합니다. timeout가 있는 형식은 wait=true를 지정합니다.
    If UO.Exists("lastobject") Then
        UO.Print(UO.Grab("lastobject"))
    End If
End Sub
```

**매개변수 및 실행 설명:**

- CompactGrab는 역사적 형식 Grab(item)=1 단위를 유지합니다. timeout가 없는 양식은 확인 대기를 강제하지 않고 CompactMoveItem를 사용합니다. timeout가 있는 형식은 wait=true를 지정합니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 지정된/수신 컨테이너로 항목을 전송하거나 항목 선택을 엽니다.
#
# Integer Boolean: 1 - 대화형 선택이 허용되거나 다음에 따라 전송이 허용/확인됩니다.
# 선택된 형태; 0 - 실패/적합한 항목 없음. 결론이 나지 않은 결과는 의미가 없습니다.
# 해당 항목이 이미 전송되었음을 나타냅니다.

Sub Main()
    # Serial 0는 즉시 0를 제공합니다. 해결되지 않은/부적절한 개체는 MoveItem를 통해 추가로 확인됩니다.
    # 서버 규칙, stack amount 및 현재 컨테이너가 결과에 영향을 미칩니다. 세 개/네 개의 인수
    # drop 좌표가 아닙니다.

    # Serial 0는 즉시 0를 제공합니다. 해결되지 않은/부적절한 개체는 MoveItem를 통해 추가로 확인됩니다. 서버 규칙, stack amount 및 현재 컨테이너가 결과에 영향을 미칩니다. 3개/4개 인수는 drop 좌표가 아닙니다.
    If UO.Exists("lastobject") Then
        UO.Print(UO.Grab(0, "lastobject", "backpack", 2000))
    End If
End Sub
```

**매개변수 및 실행 설명:**

- Serial 0는 즉시 0를 제공합니다. 해결되지 않은/부적절한 개체는 MoveItem를 통해 추가로 확인됩니다. 서버 규칙, stack amount 및 현재 컨테이너가 결과에 영향을 미칩니다. 3개/4개 인수는 drop 좌표가 아닙니다.

---

[ru](API-UO-Grab) · [en](API-UO-Grab-en) · [uk](API-UO-Grab-uk) · [de](API-UO-Grab-de) · [fr](API-UO-Grab-fr) · [it](API-UO-Grab-it) · [es](API-UO-Grab-es) · [zh-tw](API-UO-Grab-zh-tw) · [ja](API-UO-Grab-ja) · [ko](API-UO-Grab-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
