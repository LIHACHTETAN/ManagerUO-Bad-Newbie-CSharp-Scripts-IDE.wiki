[Українська](API-UO-IsNPC-Explicit) · [Русский](RU-API-UO-IsNPC-Explicit) · [English](EN-API-UO-IsNPC-Explicit) · [Deutsch](DE-API-UO-IsNPC-Explicit) · [Français](FR-API-UO-IsNPC-Explicit) · [Italiano](IT-API-UO-IsNPC-Explicit) · [Español](ES-API-UO-IsNPC-Explicit) · [繁體中文](ZH-TW-API-UO-IsNPC-Explicit) · [日本語](JA-API-UO-IsNPC-Explicit) · [한국어](KO-API-UO-IsNPC-Explicit)

# UO.IsNPC

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
int UO.IsNPC(object? arg0);
```

ロードされた mobile を明示的に渡された serial と照合します。

## 引数

- `id` - 特定のオブジェクトの必須 serial/ID: int、16 進文字列またはエイリアス self、backpack、lasttarget、lastobject、lastcontainer、laststatus、finditem、lastcorpse または name AddObject。これはgraphic/typeではありません。指定されていない名前は 0 に解決されます。このコマンドは新しいターゲットを開きません。 IsNpc のみ、引数のないフォームも登録されています。self が使用されます。
- `ObjID` - 特定のオブジェクトの必須 serial/ID: int、16 進文字列またはエイリアス self、backpack、lasttarget、lastobject、lastcontainer、laststatus、finditem、lastcorpse または name AddObject。これはgraphic/typeではありません。指定されていない名前は 0 に解決されます。このコマンドは新しいターゲットを開きません。 IsNpc のみ、引数のないフォームも登録されています。self が使用されます。

## 戻り値

int 1 - ロードされていますが、削除されていません mobile。 int 0 - 不明なオブジェクト serial またはリモートオブジェクト。 IsNPC という名前は「ノンプレイヤーキャラクターのみ」という意味ではなく、自分のキャラクターや他のプレイヤーも1 となります。

コマンドの結果は数値フラグです。1 は条件が満たされたことを意味し、0 は条件が満たされていないことを意味します。 var result = command(...) の後、(result != 0) または (result == 0) を確認します。 1 回の呼び出しの結果を保存します。呼び出しを繰り返すと、アクションを再度実行したり、すでに変更された状態を読み取ることができます。

## 動作

- ローカル クライアント モデルが読み取られます。サーバーへのリクエストはなく、待機や移動もありません。
- 結果は読書の瞬間を指します。 UO.Wait またはその他のアクションの後、オブジェクトとそのフラグが変更される場合があります。
- ゲーム マネージャーは、IsNpc と IsNPC を同じ名前のバリアントとして扱います。 C# ソース コードでは、公開形式の正確なスペルを使用してください。この結果では、プレイヤーと NPC を確実に区別することはできません。この区別のルールはサーバーによって異なります。

C# では、名前の文字の大文字と小文字が区別されます。 UO.IsNPC には引数が必要です。引数なしの形式 UO.IsNpc() では、self が選択されます。どちらの名前も、NPC 専用ではなく、プレイヤーを含む mobile をチェックします。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。自分のキャラクターのserialを確認 - 直接スクリプト

**引数と実行の流れ：**

- この C# 形式には引数が必要です。自分のキャラクターも 1 を与えます。これは mobile のテストであり、NPC に限定されるものではありません。

```csharp
int mobile = UO.IsNPC(UO.Self());
UO.Print($"Self is a loaded mobile: {mobile != 0}");
```

### 2。座標を読み取る前にロードされたターゲットを選択 - スクリプト関数

**引数と実行の流れ：**

- シリアルはlasttargetから取得されます。座標は、クライアントに既知の mobile が存在する場合にのみ読み取られます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    string target = UO.GetSerial("lasttarget");
    if (UO.IsNPC(target) == 0)
        return false;
    UO.Print($"Mobile coordinates: {UO.GetX(target)}, {UO.GetY(target)}, {UO.GetZ(target)}");
    return true;
    return null;
}
```

### 3。キャラクターとバックパックの比較 - シナリオクラス

**引数と実行の流れ：**

- ワールドに入るキャラクターはmobileで、バックパックがアイテムです。結果はローカル読み取りの瞬間を指します。

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        int character = UO.IsNPC(UO.Self());
        int bag = UO.IsNPC(UO.Backpack());
        UO.Print($"Character mobile flag: {character}; backpack mobile flag: {bag}");
        return null;
    }
}
```
