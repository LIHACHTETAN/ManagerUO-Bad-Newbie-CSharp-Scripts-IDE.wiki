[Українська](UO-Topic-gameplay-settings-Part-3) · [English](EN-UO-Topic-gameplay-settings-Part-3) · [Русский](RU-UO-Topic-gameplay-settings-Part-3) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-3) · [Français](FR-UO-Topic-gameplay-settings-Part-3) · [Italiano](IT-UO-Topic-gameplay-settings-Part-3) · [Español](ES-UO-Topic-gameplay-settings-Part-3) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-3) · [日本語](JA-UO-Topic-gameplay-settings-Part-3) · [한국어](KO-UO-Topic-gameplay-settings-Part-3)

# 실행 상태와 게임 설정 — 3

[Home](KO-Home) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [실행 상태와 게임 설정](KO-Script-Gameplay-Settings)

[1](KO-UO-Topic-gameplay-settings) · [2](KO-UO-Topic-gameplay-settings-Part-2) · [3](KO-UO-Topic-gameplay-settings-Part-3)

- [UO.AutoloadFile](KO-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) — 시작 파일 선택.
- [UO.KeepGumpOpen](KO-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) — 게임 창 열린 상태 유지.
- [UO.CommandPrefix](KO-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) — 채팅 명령 접두사.

---

<a name="uo-autoloadfile"></a>
## UO.AutoloadFile

[Українська](UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) · [English](EN-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) · [Русский](RU-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) · [Français](FR-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) · [Italiano](IT-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) · [Español](ES-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) · [日本語](JA-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) · [한국어](KO-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile)

<a name="uo-autoloadfile-signatures"></a>
### C# 시그니처

```csharp
string UO.AutoloadFile();
void UO.AutoloadFile(string path);
```

<a name="uo-autoloadfile-purpose"></a>
### 목적

인수가 없으면 읽고 인수 하나로 변경 — 시작 파일 선택.

<a name="uo-autoloadfile-parameters"></a>
### 매개변수

| 매개변수 | 형식 | 의미 |
| --- | --- | --- |
| `path` | `string` | 현재 세션의 Autoload 디렉터리에 존재하는 지원 파일 이름입니다. 기존 관리자 선택 기능으로 검증하고 저장합니다. 선택만으로 파일을 실행하거나 다시 시작하지 않습니다. |

매개변수가 없습니다. → getter.

<a name="uo-autoloadfile-returns"></a>
### 반환값

`string` — 현재 값입니다. 읽기는 동작을 시작하지 않습니다. 설정 메서드는 값을 반환하지 않습니다.

기본값: `"autoload.csx"`.

<a name="uo-autoloadfile-ownership"></a>
### 적용 범위

현재 캐릭터/세션에서 공유하는 호스트 설정입니다. 실행별 설정의 명시적 예외이며, 스크립트와 채팅은 동일하게 검증된 호스트 구성을 변경합니다.

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings)도 참고하세요.

<a name="uo-autoloadfile-behavior"></a>
### 실제 동작

관리자 Autoload 이름 공간에 존재하는 `.csx`, `.cs`, `.csproj`, `.cse`, `.dll`, `.exe`를 지원합니다. 선택은 시작 설정만 저장하며 현재 실행을 다시 시작하지 않습니다. 파일이 없으면 오류입니다.

`BadNewbieInjectionManager.SelectAutoloadFileName → SetSelectedAutoloadFile`.

<a name="uo-autoloadfile-examples"></a>
### 독립 실행 예제

실행 전에 예제 serial이나 이름을 자신의 값으로 바꾸세요. 각 블록은 숨겨진 래퍼가 없는 완전한 독립 `.csx`입니다.

```csharp
string selected = UO.AutoloadFile();
UO.Print(string.IsNullOrEmpty(selected) ? "No available startup file is selected." : selected);
```

```csharp
string existing = UO.AutoloadFile();
if (!string.IsNullOrEmpty(existing))
{
    UO.AutoloadFile(existing);
    UO.Print("Selection saved without running: " + UO.AutoloadFile());
}
```

<a name="uo-autoloadfile-chat"></a>
### 채팅에서 실행

현재 채팅 접두사를 사용합니다. 초기값은 `,`입니다. 인수는 공백으로 구분합니다. 읽기는 현재 값을 출력하며 설정은 결과를 출력하지 않습니다. Bool은 `true`/`false` 또는 `1`/`0`을 받습니다. 공백이 포함된 문자열과 전체 JSON 인수는 따옴표로 묶으세요. C#과 채팅은 같은 네이티브 명령 등록을 사용합니다.

```text
,AutoloadFile
,AutoloadFile "Autoload.csx"
```

<a name="uo-autoloadfile-related"></a>
### 관련 명령

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings) · [UO.AutoloadFile](KO-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile)

---

<a name="uo-keepgumpopen"></a>
## UO.KeepGumpOpen

[Українська](UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) · [English](EN-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) · [Русский](RU-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) · [Français](FR-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) · [Italiano](IT-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) · [Español](ES-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) · [日本語](JA-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) · [한국어](KO-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen)

<a name="uo-keepgumpopen-signatures"></a>
### C# 시그니처

```csharp
void UO.KeepGumpOpen();
void UO.KeepGumpOpen(object selector);
void UO.KeepGumpOpen(object selector, bool enabled);
```

<a name="uo-keepgumpopen-purpose"></a>
### 목적

게임 창 열린 상태 유지.

<a name="uo-keepgumpopen-parameters"></a>
### 매개변수

| 매개변수 | 형식 | 의미 |
| --- | --- | --- |
| `selector` | `object` | `"last"`는 마지막 서버 gump를 고르고, 없으면 마지막 논리 컨테이너를 고릅니다. `"all"`은 해당하는 모든 창이며, 0이 아닌 숫자는 gump ID 또는 컨테이너 serial입니다. 알 수 없는 창은 오류를 일으킵니다. |
| `enabled` | `bool` | `true`는 클라이언트의 거리 기반 자동 닫기만 막고 `false`는 다시 켭니다. 이 인수를 생략하면 `true`입니다. |

`KeepGumpOpen()` = `KeepGumpOpen("last", true)`.

<a name="uo-keepgumpopen-returns"></a>
### 반환값

`void`.

<a name="uo-keepgumpopen-ownership"></a>
### 적용 범위

이 정책은 게임 세션과 구체적인 서버 창에 속하며 GUI Profile에는 속하지 않습니다. 스크립트 종료나 UI 분리 후에도 유지됩니다. 해당 명령, 창 닫기 또는 월드 초기화가 정책을 제거합니다.

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings)도 참고하세요.

<a name="uo-keepgumpopen-behavior"></a>
### 실제 동작

세션의 논리 창 정책이 실제 클라이언트 거리 닫기 검사를 제어합니다. `all`은 이후에 열리는 해당 창에도 적용되고 개별 false는 all의 예외가 될 수 있습니다.

`GumpRetentionPolicy → PlayerMobile.CloseRangedGumps / SessionContainers / SessionServerGumps`.

서버의 닫기, 객체 삭제, 사용자의 명시적 닫기는 계속 적용됩니다. 창을 유지해도 서버 규칙을 넘어선 동작이나 최신 내용에 접근할 권한이 생기지 않습니다.

<a name="uo-keepgumpopen-examples"></a>
### 독립 실행 예제

실행 전에 예제 serial이나 이름을 자신의 값으로 바꾸세요. 각 블록은 숨겨진 래퍼가 없는 완전한 독립 `.csx`입니다.

```csharp
UO.KeepGumpOpen("last", true);
UO.Print("The last server window is protected from local distance auto-close.");
```

```csharp
UO.KeepGumpOpen("all", true);
UO.Wait(2000);
UO.KeepGumpOpen("all", false);
UO.Print("Normal local distance auto-close is restored.");
```

<a name="uo-keepgumpopen-chat"></a>
### 채팅에서 실행

현재 채팅 접두사를 사용합니다. 초기값은 `,`입니다. 인수는 공백으로 구분합니다. 읽기는 현재 값을 출력하며 설정은 결과를 출력하지 않습니다. Bool은 `true`/`false` 또는 `1`/`0`을 받습니다. 공백이 포함된 문자열과 전체 JSON 인수는 따옴표로 묶으세요. C#과 채팅은 같은 네이티브 명령 등록을 사용합니다.

```text
,KeepGumpOpen last true
,KeepGumpOpen all false
,KeepGumpOpen 0x40001234 true
```

<a name="uo-keepgumpopen-related"></a>
### 관련 명령

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings)

---

<a name="uo-commandprefix"></a>
## UO.CommandPrefix

[Українська](UO-Topic-gameplay-settings-Part-3#uo-commandprefix) · [English](EN-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) · [Русский](RU-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) · [Français](FR-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) · [Italiano](IT-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) · [Español](ES-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) · [日本語](JA-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) · [한국어](KO-UO-Topic-gameplay-settings-Part-3#uo-commandprefix)

<a name="uo-commandprefix-signatures"></a>
### C# 시그니처

```csharp
string UO.CommandPrefix();
void UO.CommandPrefix(string value);
```

<a name="uo-commandprefix-purpose"></a>
### 목적

인수가 없으면 읽고 인수 하나로 변경 — 채팅 명령 접두사.

<a name="uo-commandprefix-parameters"></a>
### 매개변수

| 매개변수 | 형식 | 의미 |
| --- | --- | --- |
| `value` | `string` | 1~8자이며 공백만으로 구성할 수 없고 CR/LF/TAB을 포함할 수 없습니다. 새 접두사는 다음 채팅 입력부터 적용됩니다. |

매개변수가 없습니다. → getter.

<a name="uo-commandprefix-returns"></a>
### 반환값

`string` — 현재 값입니다. 읽기는 동작을 시작하지 않습니다. 설정 메서드는 값을 반환하지 않습니다.

기본값: `","`.

<a name="uo-commandprefix-ownership"></a>
### 적용 범위

현재 캐릭터/세션에서 공유하는 호스트 설정입니다. 실행별 설정의 명시적 예외이며, 스크립트와 채팅은 동일하게 검증된 호스트 구성을 변경합니다.

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings)도 참고하세요.

<a name="uo-commandprefix-behavior"></a>
### 실제 동작

접두사는 기존 채팅 명령 해석기를 선택합니다. 바꾸더라도 서버에 발언을 보내거나 일반 문장을 C# 코드로 바꾸지 않습니다.

`Profile.CommandPrefix → BadNewbieInjectionManager.TryGetPrefixedCommand / ParseChatCommand`.

<a name="uo-commandprefix-examples"></a>
### 독립 실행 예제

실행 전에 예제 serial이나 이름을 자신의 값으로 바꾸세요. 각 블록은 숨겨진 래퍼가 없는 완전한 독립 `.csx`입니다.

```csharp
string prefix = UO.CommandPrefix();
UO.Print("Current chat prefix: " + prefix);
```

```csharp
string previous = UO.CommandPrefix();
try
{
    UO.CommandPrefix("!");
    UO.Print("Temporary host prefix: " + UO.CommandPrefix());
}
finally
{
    UO.CommandPrefix(previous);
}
```

<a name="uo-commandprefix-chat"></a>
### 채팅에서 실행

현재 채팅 접두사를 사용합니다. 초기값은 `,`입니다. 인수는 공백으로 구분합니다. 읽기는 현재 값을 출력하며 설정은 결과를 출력하지 않습니다. Bool은 `true`/`false` 또는 `1`/`0`을 받습니다. 공백이 포함된 문자열과 전체 JSON 인수는 따옴표로 묶으세요. C#과 채팅은 같은 네이티브 명령 등록을 사용합니다.

```text
,CommandPrefix
,CommandPrefix "!"
```

<a name="uo-commandprefix-related"></a>
### 관련 명령

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings)
