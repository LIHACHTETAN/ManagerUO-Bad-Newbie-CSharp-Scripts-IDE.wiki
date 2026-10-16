[Українська](API-UO-InfoGumps) · [Русский](RU-API-UO-InfoGumps) · [English](EN-API-UO-InfoGumps) · [Deutsch](DE-API-UO-InfoGumps) · [Français](FR-API-UO-InfoGumps) · [Italiano](IT-API-UO-InfoGumps) · [Español](ES-API-UO-InfoGumps) · [繁體中文](ZH-TW-API-UO-InfoGumps) · [日本語](JA-API-UO-InfoGumps) · [한국어](KO-API-UO-InfoGumps)

# UO.InfoGumps

## C# 시그니처

```csharp
string UO.InfoGumps();
string UO.InfoGumps(object? gump);
```

## 동작 및 반환값

Info 쿼리는 데이터를 스크립트에 반환하며 게임 창이 열려 있으면 필드 이름과 값을 분리한 표도 엽니다. 구분선, 선택, Ctrl+C와 스크롤을 지원합니다. 그래픽 창이 없으면 GUI를 만들지 않습니다. 클라이언트가 아는 정보만 제공하며 서버의 비공개 상태는 조회할 수 없습니다.

InfoGump()와 InfoGump last / Info Gump Last Gump는 마지막 활성 서버 창을 읽습니다. 명시적 ID로 특정 창을 선택할 수 있습니다. 정보 창은 마지막 서버 gump를 대체하지 않습니다. InfoGumps는 목록을 반환하고 그래픽 창이 있으면 표로 표시합니다.

## 매개변수

- `gump` — 서버 창 ID 또는 인덱스. -1은 마지막 활성 창.

접두사는 C# Scripts IDE에서 설정하며 #은 예시입니다. 인수는 공백으로 구분하고 따옴표 안의 텍스트는 하나의 인수입니다. id는 serial, type은 graphic입니다. xy x y [z]는 해당 위치의 첫 로드 개체, type만 쓰면 첫 일치 개체를 선택합니다. InfoTile(x,y,map)의 세 번째 인수는 Z가 아니라 지도입니다.

## 채팅 명령

```text
#infogumps
```

## 완전한 C# 예제

각 코드 블록은 완전한 독립 .csx입니다. 예시 serial, type과 좌표를 바꾸세요. 인수 순서와 C# 명명된 인수는 시그니처를 따릅니다.

### 1

```csharp
UO.Print(UO.InfoGumps());
```

### 2

```csharp
string report = UO.InfoGumps(0x12345678);
UO.Print(report);
```

### 3

```csharp
string ReadAllWindows() => UO.InfoGumps();
UO.Print(ReadAllWindows());
```

### 4

```csharp
new CommandSample().Execute(UO);

sealed class CommandSample
{
    public void Execute(global::ClassicUO.CSharp.CSharpGameApi api)
    {
        api.Print(api.InfoGumps());
    }
}
```

## 내부 호출

```text
CSharpGameApi.InfoGumps
  -> CSharpScriptGlobals
  -> InjectionScript.Runtime.InjectionApiUO.InfoGumps
```

```text
ClassicUOInjectionApiBridge -> YokoInfoReport -> YokoInfoGump
```
