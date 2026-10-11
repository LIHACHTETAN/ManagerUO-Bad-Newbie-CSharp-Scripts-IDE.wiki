[Українська](API-UO-IsNpc) · [Русский](RU-API-UO-IsNpc) · [English](EN-API-UO-IsNpc) · [Deutsch](DE-API-UO-IsNpc) · [Français](FR-API-UO-IsNpc) · [Italiano](IT-API-UO-IsNpc) · [Español](ES-API-UO-IsNpc) · [繁體中文](ZH-TW-API-UO-IsNpc) · [日本語](JA-API-UO-IsNpc) · [한국어](KO-API-UO-IsNpc)

# UO.IsNpc

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
int UO.IsNpc();
int UO.IsNpc(object? arg0);
```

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

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。自分のキャラクターをテストする - 直接スクリプト

**引数と実行の流れ：**

- 引数のない形式では、self が選択されます。結果 1/0 は serial ではなく、NPC とプレイヤーを区別しません。

```csharp
int mobile = UO.IsNpc();
if (mobile != 0) UO.Print("Self is a loaded mobile");
```

### 2。 mobile、オブジェクトと未知のターゲットの区別はスクリプトの機能です

**引数と実行の流れ：**

- lasttarget を事前選択します。まず、オブジェクトのロードがチェックされます。 mobile という分類は彼の敵意を定義するものではありません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    string target = UO.GetSerial("lasttarget");
    if (UO.Exists(target) == 0)
        UO.Print("Target is not loaded");
    else
        UO.Print(UO.IsNpc(target) != 0 ? "Mobile: NPC or player" : "Loaded item");
    return null;
}
```

### 3。 mobile - スクリプト クラスからのみクライアントに知られているヒットの読み取り

**引数と実行の流れ：**

- 他の人のヒットはサーバーによって正規化できます。このチェックでは完全なステータスは要求されません。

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
        string target = UO.GetSerial("lasttarget");
        if (UO.IsNpc(target) != 0)
            UO.Print($"Known hits: {UO.GetHP(target)}/{UO.GetMaxHP(target)}");
        return null;
    }
}
```
