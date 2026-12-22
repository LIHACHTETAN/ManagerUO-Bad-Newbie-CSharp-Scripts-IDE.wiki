# UO 명령 28

<a name="entry-api-uo-movethroughnpc"></a>

<a name="entry-api-uo-movethroughnpc-uomovethroughnpc"></a>
## UO.moveThroughNPC

[Українська](UO-Topic-movement-Part-2#uo-movethroughnpc) · [Русский](RU-UO-Topic-movement-Part-2#uo-movethroughnpc) · [English](EN-UO-Topic-movement-Part-2#uo-movethroughnpc) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-movethroughnpc) · [Français](FR-UO-Topic-movement-Part-2#uo-movethroughnpc) · [Italiano](IT-UO-Topic-movement-Part-2#uo-movethroughnpc) · [Español](ES-UO-Topic-movement-Part-2#uo-movethroughnpc) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-movethroughnpc) · [日本語](JA-UO-Topic-movement-Part-2#uo-movethroughnpc) · [한국어](KO-UO-Topic-movement-Part-2#uo-movethroughnpc)

<a name="entry-api-uo-movethroughnpc-uo-movethroughnpc-c-시그니처"></a>
<a name="entry-api-uo-movethroughnpc-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.moveThroughNPC();
dynamic UO.moveThroughNPC(object? value);
```

문자 통과 시도를 허용합니다.

<a name="entry-api-uo-movethroughnpc-uo-movethroughnpc-매개변수"></a>
<a name="entry-api-uo-movethroughnpc-매개변수"></a>
### 매개변수

- 숫자 체력 기준입니다. 현재 Stamina >= 기준일 때 캐릭터를 통과하려고 시도할 수 있습니다. 기본값 1000이며 0은 체력에 관계없이 시도를 허용합니다. 서버는 이동을 거부할 수 있습니다.

<a name="entry-api-uo-movethroughnpc-uo-movethroughnpc-반환값"></a>
<a name="entry-api-uo-movethroughnpc-반환값"></a>
### 반환값

int - 현재 저장된 값. 인수 없이는 읽기만 합니다. 인수를 사용하면 위의 규칙을 적용한 후 값을 반환합니다. 이것은 움직임의 결과가 아니라 설정입니다.

<a name="entry-api-uo-movethroughnpc-uo-movethroughnpc-동작"></a>
<a name="entry-api-uo-movethroughnpc-동작"></a>
### 동작

- 설정은 런타임 상태에 저장되며 시작 시 해당 명령에 의해 사용됩니다. 변경 사항은 이미 빌드된 경로를 자동으로 덮어쓰지 않습니다.
- 정상적으로 완료되면 원래 값을 반환하는 것으로 표시됩니다. 충돌 후에는 다음 복구 라인이 실행되지 않습니다.
- 숫자 체력 기준입니다. 현재 Stamina >= 기준일 때 캐릭터를 통과하려고 시도할 수 있습니다. 기본값 1000이며 0은 체력에 관계없이 시도를 허용합니다. 서버는 이동을 거부할 수 있습니다.
- 이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다. 독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

<a name="entry-api-uo-movethroughnpc-uo-movethroughnpc-독립-실행-c-스크립트"></a>
<a name="entry-api-uo-movethroughnpc-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-movethroughnpc-uo-movethroughnpc-간단한-예제"></a>
<a name="entry-api-uo-movethroughnpc-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.moveThroughNPC();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-movethroughnpc-uo-movethroughnpc-1-읽기-설정---직접-스크립트"></a>
<a name="entry-api-uo-movethroughnpc-1-읽기-설정---직접-스크립트"></a>
#### 1. 읽기 설정 - 직접 스크립트

**매개변수와 실행 흐름:**

- 인수가 없으며 상태가 변경되지 않습니다.
- value는 이 설정의 숫자 값입니다.

```csharp
var value = UO.moveThroughNPC();
UO.Print(Convert.ToString(value));
```

<a name="entry-api-uo-movethroughnpc-uo-movethroughnpc-2-명시적-값-설정---스크립트-기능"></a>
<a name="entry-api-uo-movethroughnpc-2-명시적-값-설정---스크립트-기능"></a>
#### 2. 명시적 값 설정 - 스크립트 기능

**매개변수와 실행 흐름:**

- 값=0. 정수 >=0, 음수는 0가 됩니다. 긍정적인 경우 시도가 허용됩니다. 명시적인 avoidMobiles는 단일 호출에 대한 역방향 제약 조건을 지정합니다.
- 적용된 값은 목표의 성공적인 달성이 아닌 저장된 값을 나타냅니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var applied = UO.moveThroughNPC(0);
    UO.Print("Applied: " + Convert.ToString(applied));
    return null;
}
```

<a name="entry-api-uo-movethroughnpc-uo-movethroughnpc-명령-구현"></a>
<a name="entry-api-uo-movethroughnpc-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-movethroughnpc-uo-movethroughnpc-uomovethroughnpc--uomovethroughnpc"></a>
<a name="entry-api-uo-movethroughnpc-uomovethroughnpc--uomovethroughnpc"></a>
#### `UO.moveThroughNPC()` — `UO.moveThroughNPC()`

**매개변수:** 매개변수가 없습니다.

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-F#helper-f9b0c8595e148d08).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "movethroughnpc": if (arguments.Length > 0) state.MoveThroughNpc = Math.Max(0, Arg(0)); return new InjectionValue(state.MoveThroughNpc);
```

<a name="entry-api-uo-movethroughnpc-uo-movethroughnpc-uomovethroughnpcvalue--uomovethroughnpcany"></a>
<a name="entry-api-uo-movethroughnpc-uomovethroughnpcvalue--uomovethroughnpcany"></a>
#### `UO.moveThroughNPC(value)` — `UO.moveThroughNPC(Any)`

**매개변수:** `value` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-F#helper-f9b0c8595e148d08).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "movethroughnpc": if (arguments.Length > 0) state.MoveThroughNpc = Math.Max(0, Arg(0)); return new InjectionValue(state.MoveThroughNpc);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-movethroughnpc-uo-moveturncost"></a>


<a name="entry-api-uo-moveturncost"></a>

<a name="entry-api-uo-moveturncost-uomoveturncost"></a>
## UO.moveTurnCost

[Українська](UO-Topic-movement-Part-2#uo-moveturncost) · [Русский](RU-UO-Topic-movement-Part-2#uo-moveturncost) · [English](EN-UO-Topic-movement-Part-2#uo-moveturncost) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-moveturncost) · [Français](FR-UO-Topic-movement-Part-2#uo-moveturncost) · [Italiano](IT-UO-Topic-movement-Part-2#uo-moveturncost) · [Español](ES-UO-Topic-movement-Part-2#uo-moveturncost) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-moveturncost) · [日本語](JA-UO-Topic-movement-Part-2#uo-moveturncost) · [한국어](KO-UO-Topic-movement-Part-2#uo-moveturncost)

<a name="entry-api-uo-moveturncost-uo-moveturncost-c-시그니처"></a>
<a name="entry-api-uo-moveturncost-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.moveTurnCost();
dynamic UO.moveTurnCost(object? value);
```

경로를 찾을 때 방향을 바꾸는 데 추가 비용이 듭니다.

<a name="entry-api-uo-moveturncost-uo-moveturncost-매개변수"></a>
<a name="entry-api-uo-moveturncost-매개변수"></a>
### 매개변수

- `value` — 선택적인 새 값입니다. 정수 >=0, 음수는 0가 됩니다. 이것은 밀리초가 아닌 경로의 가중치입니다. 직선 단계의 비용은 10, 대각선 단계의 비용은 14이며 이는 턴당 추가입니다.

<a name="entry-api-uo-moveturncost-uo-moveturncost-반환값"></a>
<a name="entry-api-uo-moveturncost-반환값"></a>
### 반환값

int - 현재 저장된 값. 인수 없이는 읽기만 합니다. 인수를 사용하면 위의 규칙을 적용한 후 값을 반환합니다. 이것은 움직임의 결과가 아니라 설정입니다.

<a name="entry-api-uo-moveturncost-uo-moveturncost-동작"></a>
<a name="entry-api-uo-moveturncost-동작"></a>
### 동작

- 설정은 런타임 상태에 저장되며 시작 시 해당 명령에 의해 사용됩니다. 변경 사항은 이미 빌드된 경로를 자동으로 덮어쓰지 않습니다.
- 정상적으로 완료되면 원래 값을 반환하는 것으로 표시됩니다. 충돌 후에는 다음 복구 라인이 실행되지 않습니다.
- 이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다. 독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

<a name="entry-api-uo-moveturncost-uo-moveturncost-독립-실행-c-스크립트"></a>
<a name="entry-api-uo-moveturncost-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-moveturncost-uo-moveturncost-간단한-예제"></a>
<a name="entry-api-uo-moveturncost-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.moveTurnCost();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-moveturncost-uo-moveturncost-1-읽기-설정---직접-스크립트"></a>
<a name="entry-api-uo-moveturncost-1-읽기-설정---직접-스크립트"></a>
#### 1. 읽기 설정 - 직접 스크립트

**매개변수와 실행 흐름:**

- 인수가 없으며 상태가 변경되지 않습니다.
- value는 이 설정의 숫자 값입니다.

```csharp
var value = UO.moveTurnCost();
UO.Print(Convert.ToString(value));
```

<a name="entry-api-uo-moveturncost-uo-moveturncost-2-명시적-값-설정---스크립트-기능"></a>
<a name="entry-api-uo-moveturncost-2-명시적-값-설정---스크립트-기능"></a>
#### 2. 명시적 값 설정 - 스크립트 기능

**매개변수와 실행 흐름:**

- 값=14. 정수 >=0, 음수는 0가 됩니다. 이것은 밀리초가 아닌 경로의 가중치입니다. 직선 단계의 비용은 10, 대각선 단계의 비용은 14이며 이는 턴당 추가입니다.
- 적용된 값은 목표의 성공적인 달성이 아닌 저장된 값을 나타냅니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var applied = UO.moveTurnCost(14);
    UO.Print("Applied: " + Convert.ToString(applied));
    return null;
}
```

<a name="entry-api-uo-moveturncost-uo-moveturncost-명령-구현"></a>
<a name="entry-api-uo-moveturncost-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-moveturncost-uo-moveturncost-uomoveturncost--uomoveturncost"></a>
<a name="entry-api-uo-moveturncost-uomoveturncost--uomoveturncost"></a>
#### `UO.moveTurnCost()` — `UO.moveTurnCost()`

**매개변수:** 매개변수가 없습니다.

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-0#helper-0e870fcf2f8238aa).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "moveturncost": if (arguments.Length > 0) state.MoveTurnCost = Math.Max(0, Arg(0)); return new InjectionValue(state.MoveTurnCost);
```

<a name="entry-api-uo-moveturncost-uo-moveturncost-uomoveturncostvalue--uomoveturncostany"></a>
<a name="entry-api-uo-moveturncost-uomoveturncostvalue--uomoveturncostany"></a>
#### `UO.moveTurnCost(value)` — `UO.moveTurnCost(Any)`

**매개변수:** `value` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-0#helper-0e870fcf2f8238aa).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "moveturncost": if (arguments.Length > 0) state.MoveTurnCost = Math.Max(0, Arg(0)); return new InjectionValue(state.MoveTurnCost);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

[UO.LimitMove](KO-API-UO-LimitMove) — 이동 거리 제한. UO.LimitMove는 목적지 거리를 제한합니다. 기본값은 2000이고 0은 무제한입니다. 숨겨진 4096걸음/노드 및 10000노드 제한은 없습니다. 작업은 중단 가능한 단위로 나뉩니다. GetPathArray는 moveThroughNPC 체력 기준과 moveOpenDoor를 따릅니다.


