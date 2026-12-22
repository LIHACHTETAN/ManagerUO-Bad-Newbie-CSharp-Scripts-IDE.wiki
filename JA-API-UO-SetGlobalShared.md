[Українська](API-UO-SetGlobalShared) · [Русский](RU-API-UO-SetGlobalShared) · [English](EN-API-UO-SetGlobalShared) · [Deutsch](DE-API-UO-SetGlobalShared) · [Français](FR-API-UO-SetGlobalShared) · [Italiano](IT-API-UO-SetGlobalShared) · [Español](ES-API-UO-SetGlobalShared) · [繁體中文](ZH-TW-API-UO-SetGlobalShared) · [日本語](JA-API-UO-SetGlobalShared) · [한국어](KO-API-UO-SetGlobalShared)

# UO.SetGlobalShared

## C# シグネチャ

```csharp
void UO.SetGlobalShared(object? name, object? value);
```

## 動作と戻り値

SetGlobal と GetGlobal はすべてのスクリプト、プロファイル、Full Client/Client プロセスで共有されます。値は文字列で、存在しないキーは "N/A" です。キーは大文字と小文字を区別し、region 形式は region/name の組を使用します。Manager/Game Manager/CSharp/globals.json をプロセス間ロックで読み直し、再起動後も保持します。Shared 形式も同じ保存先です。

## 引数

- `name` — 大文字と小文字を区別する共有キー名。
- `value` — 文字列として保存する値。

各コードブロックは独立した完全な .csx です。例の serial、type、座標を置き換えてください。引数順序と C# の名前付き引数はシグネチャに従います。

## チャットコマンド

```text
#setglobalshared team.delay 350
```

## 完全な C# の例

各コードブロックは独立した完全な .csx です。例の serial、type、座標を置き換えてください。引数順序と C# の名前付き引数はシグネチャに従います。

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

## 内部呼び出し

```text
CSharpGameApi.SetGlobalShared
  -> CSharpScriptGlobals
  -> InjectionScript.Runtime.State.Globals.SetGlobalShared
```

```text
Globals -> SharedGlobalStore -> named mutex -> atomic JSON replacement
```


[InjectionScript.Runtime.State.SharedGlobalStore.Set](JA-Runtime-Helpers-2#helper-2b04b57be6653635)

<!-- SOURCE-HELPER-DOCUMENTATION -->
## コマンドの実装

ソースコードの抜粋 `Globals.cs`.

```csharp INTERNALIMPLEMENTATION
        public static void SetGlobalShared(string name, string value) => Store.Set(name, value);
        public static void SetGlobalShared(string name, int value) => SetGlobalShared(name, value.ToString(CultureInfo.InvariantCulture));
        public static void SetGlobalShared(string name, double value) => SetGlobalShared(name, value.ToString(CultureInfo.InvariantCulture));
```

- **呼び出し先または参照先** · `Globals.SetGlobalShared` → `SharedGlobalStore.Set`

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
