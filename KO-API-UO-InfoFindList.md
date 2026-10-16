[Українська](API-UO-InfoFindList) · [Русский](RU-API-UO-InfoFindList) · [English](EN-API-UO-InfoFindList) · [Deutsch](DE-API-UO-InfoFindList) · [Français](FR-API-UO-InfoFindList) · [Italiano](IT-API-UO-InfoFindList) · [Español](ES-API-UO-InfoFindList) · [繁體中文](ZH-TW-API-UO-InfoFindList) · [日本語](JA-API-UO-InfoFindList) · [한국어](KO-API-UO-InfoFindList)

# UO.InfoFindList

## C# 시그니처

```csharp
string UO.InfoFindList();
```

## 동작 및 반환값

Info 쿼리는 데이터를 스크립트에 반환하며 게임 창이 열려 있으면 필드 이름과 값을 분리한 표도 엽니다. 구분선, 선택, Ctrl+C와 스크롤을 지원합니다. 그래픽 창이 없으면 GUI를 만들지 않습니다. 클라이언트가 아는 정보만 제공하며 서버의 비공개 상태는 조회할 수 없습니다.

Info는 아이템이나 캐릭터, InfoTile은 지형과 정적 개체, InfoGump는 지정 서버 창, InfoGumps는 활성 서버 창 목록을 조사합니다. Info와 InfoTile에 인수가 없으면 그래픽 대상 커서를 요청합니다. 창이 없으면 serial 또는 좌표를 지정하세요. 인수 없는 반환 문자열은 대상 선택 안내입니다.

## 매개변수

매개변수 없음.

접두사는 C# Scripts IDE에서 설정하며 #은 예시입니다. 인수는 공백으로 구분하고 따옴표 안의 텍스트는 하나의 인수입니다. id는 serial, type은 graphic입니다. xy x y [z]는 해당 위치의 첫 로드 개체, type만 쓰면 첫 일치 개체를 선택합니다. InfoTile(x,y,map)의 세 번째 인수는 Z가 아니라 지도입니다.

## 채팅 명령

```text
#infofindlist
```

## 완전한 C# 예제

각 코드 블록은 완전한 독립 .csx입니다. 예시 serial, type과 좌표를 바꾸세요. 인수 순서와 C# 명명된 인수는 시그니처를 따릅니다.

### 1

```csharp
UO.Print(UO.InfoFindList());
```

### 2

```csharp
string ReadDefinitions() => UO.InfoFindList();
UO.Print(ReadDefinitions());
```

### 3

```csharp
string report = UO.InfoFindList();
foreach (string line in report.Split('\n'))
    UO.Print(line);
```

### 4

```csharp
new CommandSample().Execute(UO);

sealed class CommandSample
{
    public void Execute(global::ClassicUO.CSharp.CSharpGameApi api)
    {
        api.Print(api.InfoFindList());
    }
}
```

## 내부 호출

```text
CSharpGameApi.InfoFindList
  -> CSharpScriptGlobals
  -> InjectionScript.Runtime.InjectionApiUO.InfoFindList
```

```text
ClassicUOInjectionApiBridge -> YokoInfoReport -> YokoInfoGump
```
