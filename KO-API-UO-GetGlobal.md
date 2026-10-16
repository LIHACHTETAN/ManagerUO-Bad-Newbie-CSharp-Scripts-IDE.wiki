[Українська](API-UO-GetGlobal) · [Русский](RU-API-UO-GetGlobal) · [English](EN-API-UO-GetGlobal) · [Deutsch](DE-API-UO-GetGlobal) · [Français](FR-API-UO-GetGlobal) · [Italiano](IT-API-UO-GetGlobal) · [Español](ES-API-UO-GetGlobal) · [繁體中文](ZH-TW-API-UO-GetGlobal) · [日本語](JA-API-UO-GetGlobal) · [한국어](KO-API-UO-GetGlobal)

# UO.GetGlobal

## C# 시그니처

```csharp
string UO.GetGlobal(object? name);
dynamic UO.GetGlobal(object? globalRegion, object? varName);
```

## 동작 및 반환값

SetGlobal과 GetGlobal은 모든 스크립트, 프로필과 Full Client/Client 프로세스에서 공유합니다. 값은 문자열이고 없는 키는 "N/A"입니다. 키는 대소문자를 구분하며 region 형식은 region/name 쌍입니다. Manager/Game Manager/CSharp/globals.json을 프로세스 간 잠금으로 새로 읽고 재시작 후에도 보존합니다. Shared 형식도 같은 저장소입니다.

## 매개변수

- `globalRegion` — 키 이름과 결합하는 네임스페이스.
- `name` — 대소문자를 구분하는 공유 키 이름.
- `varName` — 대소문자를 구분하는 공유 키 이름.

각 코드 블록은 완전한 독립 .csx입니다. 예시 serial, type과 좌표를 바꾸세요. 인수 순서와 C# 명명된 인수는 시그니처를 따릅니다.

## 채팅 명령

```text
#getglobal team.target
#get global team.message
```

## 완전한 C# 예제

각 코드 블록은 완전한 독립 .csx입니다. 예시 serial, type과 좌표를 바꾸세요. 인수 순서와 C# 명명된 인수는 시그니처를 따릅니다.

### 1

```csharp
string value = UO.GetGlobal("team.target");
UO.Print(value);
```

### 2

```csharp
string value = UO.GetGlobal("team.delay");
if (int.TryParse(value, out int milliseconds))
    UO.Print(milliseconds.ToString());
```

### 3

```csharp
UO.Print(Convert.ToString(UO.GetGlobal("team", "delay")));
```

### 4

```csharp
new CommandSample().Execute(UO);

sealed class CommandSample
{
    public void Execute(global::ClassicUO.CSharp.CSharpGameApi api)
    {
        string value = api.GetGlobal("team.target");
        api.Print(value);
    }
}
```

## 내부 호출

```text
CSharpGameApi.GetGlobal
  -> CSharpScriptGlobals
  -> InjectionScript.Runtime.InjectionApiUO.RegisterClientApiCompatibility
  -> InjectionScript.Runtime.State.Globals.GetGlobal
```

```text
Globals -> SharedGlobalStore -> named mutex -> atomic JSON replacement
```


[InjectionScript.Runtime.State.SharedGlobalStore.Get](KO-Runtime-Helpers-3#helper-3cf9192f0044e883)
