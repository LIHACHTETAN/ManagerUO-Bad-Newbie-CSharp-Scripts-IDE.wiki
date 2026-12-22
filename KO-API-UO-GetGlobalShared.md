[Українська](API-UO-GetGlobalShared) · [Русский](RU-API-UO-GetGlobalShared) · [English](EN-API-UO-GetGlobalShared) · [Deutsch](DE-API-UO-GetGlobalShared) · [Français](FR-API-UO-GetGlobalShared) · [Italiano](IT-API-UO-GetGlobalShared) · [Español](ES-API-UO-GetGlobalShared) · [繁體中文](ZH-TW-API-UO-GetGlobalShared) · [日本語](JA-API-UO-GetGlobalShared) · [한국어](KO-API-UO-GetGlobalShared)

# UO.GetGlobalShared

## C# 시그니처

```csharp
string UO.GetGlobalShared(object? name);
```

## 동작 및 반환값

SetGlobal과 GetGlobal은 모든 스크립트, 프로필과 Full Client/Client 프로세스에서 공유합니다. 값은 문자열이고 없는 키는 "N/A"입니다. 키는 대소문자를 구분하며 region 형식은 region/name 쌍입니다. Manager/Game Manager/CSharp/globals.json을 프로세스 간 잠금으로 새로 읽고 재시작 후에도 보존합니다. Shared 형식도 같은 저장소입니다.

## 매개변수

- `name` — 대소문자를 구분하는 공유 키 이름.

각 코드 블록은 완전한 독립 .csx입니다. 예시 serial, type과 좌표를 바꾸세요. 인수 순서와 C# 명명된 인수는 시그니처를 따릅니다.

## 채팅 명령

```text
#getglobalshared team.delay
```

## 완전한 C# 예제

각 코드 블록은 완전한 독립 .csx입니다. 예시 serial, type과 좌표를 바꾸세요. 인수 순서와 C# 명명된 인수는 시그니처를 따릅니다.

### 1

```csharp
UO.Print(UO.GetGlobalShared("team.target"));
```

### 2

```csharp
UO.SetGlobal("team.message", "Привіт");
string value = UO.GetGlobalShared("team.message");
UO.Print(value);
```

### 3

```csharp
foreach (string key in new[] { "team.target", "team.delay" })
    UO.Print(UO.GetGlobalShared(key));
```

### 4

```csharp
new CommandSample().Execute(UO);

sealed class CommandSample
{
    public void Execute(global::ClassicUO.CSharp.CSharpGameApi api)
    {
        api.Print(api.GetGlobalShared("team.target"));
    }
}
```

## 내부 호출

```text
CSharpGameApi.GetGlobalShared
  -> CSharpScriptGlobals
  -> InjectionScript.Runtime.State.Globals.GetGlobalShared
```

```text
Globals -> SharedGlobalStore -> named mutex -> atomic JSON replacement
```


[InjectionScript.Runtime.State.SharedGlobalStore.Get](KO-Runtime-Helpers-3#helper-3cf9192f0044e883)

<!-- SOURCE-HELPER-DOCUMENTATION -->
## 명령 구현

소스 코드 발췌 `Globals.cs`.

```csharp INTERNALIMPLEMENTATION
        public static string GetGlobalShared(string name) => Store.Get(name);
```

- **호출하거나 사용함** · `Globals.GetGlobalShared` → `SharedGlobalStore.Get`

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
