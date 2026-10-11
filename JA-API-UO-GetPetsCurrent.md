[Українська](API-UO-GetPetsCurrent) · [Русский](RU-API-UO-GetPetsCurrent) · [English](EN-API-UO-GetPetsCurrent) · [Deutsch](DE-API-UO-GetPetsCurrent) · [Français](FR-API-UO-GetPetsCurrent) · [Italiano](IT-API-UO-GetPetsCurrent) · [Español](ES-API-UO-GetPetsCurrent) · [繁體中文](ZH-TW-API-UO-GetPetsCurrent) · [日本語](JA-API-UO-GetPetsCurrent) · [한국어](KO-API-UO-GetPetsCurrent)

# UO.GetPetsCurrent

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
int UO.GetPetsCurrent();
```

キャラクターに次の飼い慣らされたクリーチャーまたは召喚されたクリーチャーのための十分なスペースがあるかどうかを事前に判断するのに役立ちます。 Followers は占有されている制御スロットを示し、FollowersMax はその合計制限を示します。これは近くにいる動物の数や移動コマンドFollowではありません。
キャラクターのステータス カウンター、つまり占有されているペット コントロール スロットを読み取ります。

## 引数

パラメータはありません。

## 戻り値

int - 占有されているペット コントロール スロット、クライアント モデルの 0..255。 0 は、実際の値である場合もあれば、データがない場合もあれば、紛失または破壊されたプレーヤーである場合もあります。これは数量であり、bool、ID、type ではありません。1 は 1 単位を意味し、成功ではありません。このコマンドはオブジェクトを反復処理せず、配列を返しません。

## 動作

- たとえば、5 の 3 は占有されていますが、スロット 2 は空いています。値4は、1つのスロットに4体のクリーチャー、4体に1体、またはその他の組み合わせを意味します。 2 のクリーチャーの場合、「ビジー < 最大」チェック スロットでは十分ではありません。最大 - 現在 >= 2 が必要です。特定のクリーチャーのコストと制限はサーバーによって決定されます。 FollowersMax を定数 5 に置き換えないでください。
- 0 は、ペットの紛失、死亡、または解放を証明するものではありません。ペットが空であるか、ステータスがまだ更新されていない可能性があります。カウンタの増加は、制御が変更されたことを示す追加の兆候にすぎません。どのクリーチャーが飼い慣らされるかは決まりません。サーバーやペット自体からのメッセージも確認してください。これらのスロットは厩舎内の場所と同じではありません。
- このコマンドには引数はかかりません。上記の正確な署名を使用してください。
- 現在の Player が存在し、破棄されていない場合、ゲーム スレッドの読み取りには Player.Followers がかかります。それ以外の場合は、0。装備はソートされず、ボーナスは再計算されず、ステータスは要求されず、更新を待つこともありません。現在のゴーストは破壊されたプレイヤーと同等ではありません。
- PetsCurrent/Followers は、ステータス type >= 3 から占有されている制御スロットを報告します。 1 匹のペットが複数のスロットを占有することができます。召喚および飼い慣らされた生き物のルールはサーバーによって設定されます。これは、表示されている mobile の数でも、ID ペットのリストでも、近くにある動物の数でもありません。
- CharacterStatus は更新前に必要な本体をチェックします。 Weight は独自の拡張ステータス、スロット - type 3、Luck - type 4、サーバー WeightMax - type 5 で利用可能です。オプションのカウンターのないコンパクト/古いパッケージは、以前のキャッシュを残します。新しいプレーヤーは最初から始まります。この呼び出しは、新しいステータスの受信を証明するものではありません。
- RegisterCharacterGetterAliases は、欠落している引数なしの関数とフィールドのインライン名を追加します。既存の互換性ブランチは同じブリッジ フィールドを読み取ります。名前の大文字と小文字は重要ではありません。括弧のない組み込み関数は、変数によってオーバーライドされない場合、再度読み取られます。
- 呼び出しごとに、ローカル データが新たに読み取られます。変数にはスナップショットが保存されます。個々の読み取りは異なるサーバー更新を受信する場合があります。ゼロ以外の結果は接続をテストしません。ゼロには値を指定することも、データを指定しないこともできます。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。終了する前に利用可能なスロットを計算する - 直接スクリプト

**引数と実行の流れ：**

- 現在 - ビジー、最大 - 制限、freeSlots - 差。制限値が不明またはゼロである場合、またはデータに一貫性がない場合、この例はスペースが空いていることを表明せずに終了します。このコマンドは最新のステータスを読み取るだけであり、新しい更新は要求しません。

```csharp
var current = UO.GetPetsCurrent();
var maximum = UO.FollowersMax();
if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(current > maximum))
{
    UO.Print("Follower status is unavailable or inconsistent");
    return null;
}
var freeSlots = maximum - current;
UO.Print("Control slots: " + Convert.ToString(current) + "/" + Convert.ToString(maximum));
UO.Print("Free slots: " + Convert.ToString(freeSlots));

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。動物を飼いならす前に容量を確認 - スクリプト機能

**引数と実行の流れ：**

- まず、ID が lasttarget に入るように、目的の動物を選択します。 requiredSlots=2 - 設定例。サーバー上のこのクリーチャーの実際のコストに置き換えてください。十分なスペースがない場合、ターゲットは設定されず、スキルは呼び出されません。それ以外の場合、ターゲットのキューは単一の引数 UseSkill("Animal Taming") の前に準備されます。試みを開始しても成功が保証されるわけではありません。スキル、範囲、飼いならしやすさ、サーバーの応答が重要です。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var requiredSlots = 2;
    var current = UO.GetPetsCurrent();
    var maximum = UO.FollowersMax();
    if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(maximum - current < requiredSlots))
    {
        UO.Print("Not enough known control slots");
        return null;
    }

    var animal = UO.LastTarget();
    if (Truth(animal == 0))
    {
        UO.Print("Select the animal first");
        return null;
    }

    UO.WaitTargetObject(animal);
    UO.UseSkill("Animal Taming");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。異なるコストのクリーチャーの再利用チェック - シナリオ クラス

**引数と実行の流れ：**

- CanAddFollower は、新しい UO コマンドではなく、完全に宣言されたユーザー ヘルパーです。十分なキャッシュ制限がある場合は 1/true を返し、そうでない場合は 0/false を返します。 extraSlots パラメータは追加されるクリーチャーのコストであり、type/ID ではありません。 2 - 例;この機能は飼いならしたり召喚したりするものではありません。アクションの直前にチェックを繰り返す必要があります。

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
        if (Truth(CanAddFollower(2)))
        {
            UO.Print("Capacity check passed; verify the creature cost before acting");
        }
        else
        {
            UO.Print("Insufficient capacity or unavailable status");
        }

        return null;
    }

    dynamic CanAddFollower(dynamic extraSlots)
    {
        if (Truth(extraSlots < 0) || Truth(UO.Self() == 0))
        {
            return false;
        }

        var current = UO.GetPetsCurrent();
        var maximum = UO.PetsMax();
        if (Truth(maximum <= 0))
        {
            return false;
        }

        return extraSlots <= maximum - current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
