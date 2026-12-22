[Українська](API-UO-SetGlobalShared) · [Русский](RU-API-UO-SetGlobalShared) · [English](EN-API-UO-SetGlobalShared) · [Deutsch](DE-API-UO-SetGlobalShared) · [Français](FR-API-UO-SetGlobalShared) · [Italiano](IT-API-UO-SetGlobalShared) · [Español](ES-API-UO-SetGlobalShared) · [繁體中文](ZH-TW-API-UO-SetGlobalShared) · [日本語](JA-API-UO-SetGlobalShared) · [한국어](KO-API-UO-SetGlobalShared)

# UO.SetGlobalShared

## C# 시그니처

```csharp
void UO.SetGlobalShared(object? name, object? value);
```

## 동작 및 반환값

SetGlobal과 GetGlobal은 모든 스크립트, 프로필과 Full Client/Client 프로세스에서 공유합니다. 값은 문자열이고 없는 키는 "N/A"입니다. 키는 대소문자를 구분하며 region 형식은 region/name 쌍입니다. Manager/Game Manager/CSharp/globals.json을 프로세스 간 잠금으로 새로 읽고 재시작 후에도 보존합니다. Shared 형식도 같은 저장소입니다.

## 매개변수

- `name` — 대소문자를 구분하는 공유 키 이름.
- `value` — 텍스트로 저장되는 값.

각 코드 블록은 완전한 독립 .csx입니다. 예시 serial, type과 좌표를 바꾸세요. 인수 순서와 C# 명명된 인수는 시그니처를 따릅니다.

## 채팅 명령

```text
#setglobalshared team.delay 350
```

## 완전한 C# 예제

각 코드 블록은 완전한 독립 .csx입니다. 예시 serial, type과 좌표를 바꾸세요. 인수 순서와 C# 명명된 인수는 시그니처를 따릅니다.

### 1

```csharp
UO.SetGlobalShared("team.target", 0x40001234);
UO.Print(UO.GetGlobal("team.target"));
```

### 2

```csharp
UO.SetGlobal("team.message", "Привіт");
UO.Print(UO.GetGlobalShared("team.message"));
```

### 3

```csharp
string key = "team.delay";
UO.SetGlobalShared(key, 350);
UO.Print(UO.GetGlobalShared(key));
```

### 4

```csharp
new CommandSample().Execute(UO);

sealed class CommandSample
{
    public void Execute(global::ClassicUO.CSharp.CSharpGameApi api)
    {
        api.SetGlobalShared("team.target", 0x40001234);
        api.Print(api.GetGlobal("team.target"));
    }
}
```

## 내부 호출

```text
CSharpGameApi.SetGlobalShared
  -> CSharpScriptGlobals
  -> InjectionScript.Runtime.State.Globals.SetGlobalShared
```

```text
Globals -> SharedGlobalStore -> named mutex -> atomic JSON replacement
```


[InjectionScript.Runtime.State.SharedGlobalStore.Set](KO-Runtime-Helpers-2#helper-2b04b57be6653635)

<!-- SOURCE-HELPER-DOCUMENTATION -->
## 명령 구현

소스 코드 발췌 `Globals.cs`.

```csharp INTERNALIMPLEMENTATION
        public static void SetGlobalShared(string name, string value) => Store.Set(name, value);
        public static void SetGlobalShared(string name, int value) => SetGlobalShared(name, value.ToString(CultureInfo.InvariantCulture));
        public static void SetGlobalShared(string name, double value) => SetGlobalShared(name, value.ToString(CultureInfo.InvariantCulture));
```

- **호출하거나 사용함** · `Globals.SetGlobalShared` → `SharedGlobalStore.Set`

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
