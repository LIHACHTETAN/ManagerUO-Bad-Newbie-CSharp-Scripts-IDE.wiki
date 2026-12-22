[Українська](API-UO-InfoColor) · [Русский](RU-API-UO-InfoColor) · [English](EN-API-UO-InfoColor) · [Deutsch](DE-API-UO-InfoColor) · [Français](FR-API-UO-InfoColor) · [Italiano](IT-API-UO-InfoColor) · [Español](ES-API-UO-InfoColor) · [繁體中文](ZH-TW-API-UO-InfoColor) · [日本語](JA-API-UO-InfoColor) · [한국어](KO-API-UO-InfoColor)

# UO.InfoColor

[진입점 구현](KO-Runtime-Entry-Points#entry-uo-infocolor)

## C# 시그니처

```csharp
string UO.InfoColor();
string UO.InfoColor(object? serial);
```

## 동작 및 반환값

호출 위치가 표시 방식을 결정합니다. 게임의 그래픽 채팅 명령은 필드, 값, Ctrl+C와 스크롤이 있는 표를 엽니다. 일반 C# 스크립트는 게임 창이 열려 있어도 창이나 타깃 없이 보고서 문자열만 받습니다. 클라이언트가 알고 있는 데이터만 사용할 수 있습니다.

게임 채팅이나 키에 지정한 명령에서 인수 없이 `InfoColor`를 실행하면 타깃 커서가 표시됩니다. 아이템이나 캐릭터를 선택하면 색상을 확인할 수 있습니다. Esc 키로 선택을 취소합니다. `serial`을 지정하면 보고서가 즉시 열립니다. 일반 C# 스크립트에서 `UO.InfoColor()`는 마지막 타깃의 색상을 읽습니다.

## 매개변수

- `serial` — 객체 시리얼 번호 또는 저장된 별칭.

접두사는 C# Scripts IDE에서 설정합니다. 예제의 `#`은 설정한 접두사를 나타냅니다.

## 채팅 명령

```text
#infocolor
#infocolor 0x40001234
```

## 완전한 C# 예제

각 코드 블록은 완전한 독립 .csx입니다. 예시 serial, type과 좌표를 바꾸세요. 인수 순서와 C# 명명된 인수는 시그니처를 따릅니다.

### 1

```csharp
UO.Print(UO.InfoColor(0x40001234));
```

### 2

```csharp
string report = UO.InfoColor();
UO.Print(report);
```

### 3

```csharp
foreach (int serial in new[] { 0x40001234, 0x40005678 })
    UO.Print(UO.InfoColor(serial));
```

### 4

```csharp
new CommandSample().Execute(UO);

sealed class CommandSample
{
    public void Execute(global::ClassicUO.CSharp.CSharpGameApi api)
    {
        api.Print(api.InfoColor(0x40001234));
    }
}
```

## 내부 호출

```text
CSharpGameApi.InfoColor
  -> CSharpScriptGlobals
  -> InjectionScript.Runtime.InjectionApiUO.InfoColor
```

```text
ClassicUOInjectionApiBridge -> BadNewbieInfoReport -> BadNewbieInfoGump
```
