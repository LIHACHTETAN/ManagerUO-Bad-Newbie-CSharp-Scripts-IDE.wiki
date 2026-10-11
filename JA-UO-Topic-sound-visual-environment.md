[Українська](UO-Topic-sound-visual-environment) · [Русский](RU-UO-Topic-sound-visual-environment) · [English](EN-UO-Topic-sound-visual-environment) · [Deutsch](DE-UO-Topic-sound-visual-environment) · [Français](FR-UO-Topic-sound-visual-environment) · [Italiano](IT-UO-Topic-sound-visual-environment) · [Español](ES-UO-Topic-sound-visual-environment) · [繁體中文](ZH-TW-UO-Topic-sound-visual-environment) · [日本語](JA-UO-Topic-sound-visual-environment) · [한국어](KO-UO-Topic-sound-visual-environment)

# Sound と視覚環境

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

音、照明、季節、クライアントの天候の影響。

## セクション

|トピック |コマンドと説明 |
| --- | --- |
| Sound | [UO.Sound](JA-UO-Topic-sound-visual-environment#uo-sound) |
| PlayWav | [UO.PlayWav](JA-UO-Topic-sound-visual-environment#uo-playwav) |
| Light | [UO.Light](JA-UO-Topic-sound-visual-environment#uo-light) |
| Season | [UO.SetSeason](JA-UO-Topic-sound-visual-environment#uo-setseason) |
| Weather Filter | [UO.FilterWeather](JA-UO-Topic-sound-visual-environment#uo-filterweather) |

<a id="все-команды-темы"></a>
## すべてのテーマコマンド

### 環境

[UO.Sound](JA-UO-Topic-sound-visual-environment#uo-sound) · [UO.PlayWav](JA-UO-Topic-sound-visual-environment#uo-playwav) · [UO.Alarm](JA-UO-Topic-sound-visual-environment#uo-alarm) · [UO.Light](JA-UO-Topic-sound-visual-environment#uo-light) · [UO.SetSeason](JA-UO-Topic-sound-visual-environment#uo-setseason) · [UO.FilterWeather](JA-UO-Topic-sound-visual-environment#uo-filterweather) · [UO.TicksAnim](JA-UO-Topic-sound-visual-environment#uo-ticksanim)

## このトピックに関する例

各コマンド カードには、直接コード、関数、クラスなどのいくつかの独立したシナリオがあります。以下は厳選された短いシナリオです。制限と完全な分析がカードに含まれています。

### UO.PlayWav

[パラメータ、結果、およびすべてのシナリオ](JA-UO-Topic-sound-visual-environment#uo-playwav)

```csharp
UO.Print(UO.PlayWav("alert.wav"));
```

### UO.Light

[パラメータ、結果、およびすべてのシナリオ](JA-UO-Topic-sound-visual-environment#uo-light)

```csharp
UO.Light();
```

## コマンドの完全なリファレンス

---

<a name="uo-alarm"></a>
## UO.Alarm

[Українська](UO-Topic-sound-visual-environment#uo-alarm) · [Русский](RU-UO-Topic-sound-visual-environment#uo-alarm) · [English](EN-UO-Topic-sound-visual-environment#uo-alarm) · [Deutsch](DE-UO-Topic-sound-visual-environment#uo-alarm) · [Français](FR-UO-Topic-sound-visual-environment#uo-alarm) · [Italiano](IT-UO-Topic-sound-visual-environment#uo-alarm) · [Español](ES-UO-Topic-sound-visual-environment#uo-alarm) · [繁體中文](ZH-TW-UO-Topic-sound-visual-environment#uo-alarm) · [日本語](JA-UO-Topic-sound-visual-environment#uo-alarm) · [한국어](KO-UO-Topic-sound-visual-environment#uo-alarm)

<a name="uo-alarm-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.Alarm();
```

「Alarm」という単語をローカルの ClassicUO syslog に出力します。スクリプト内の条件の発生に関するメモとして使用します。

<a name="uo-alarm-引数"></a>
### 引数

パラメータはありません。

<a name="uo-alarm-戻り値"></a>
### 戻り値

void - 値なし。別行で実行してください。これは、bool ではなく、ユーザーがメッセージを見たという確認でもありません。

<a name="uo-alarm-動作"></a>
### 動作

- パラメータのないフォームUO.Alarm()のみが登録されます。独自のテキストについては、UO.Print(text) を使用してください。
- このコマンドは、サウンドの再生、アイコンの点滅、またはウィンドウのアクティブ化を行いません。メッセージはローカルに残ります。ゲーム チャットには送信されません。

<a name="uo-alarm-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-alarm-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.Alarm");
UO.Alarm();
```

<a name="uo-alarm-1ジャーナルにマークを付ける---直接スクリプト"></a>
#### 1。ジャーナルにマークを付ける - 直接スクリプト

**引数と実行の流れ：**

- パラメータはありません。 Alarm という単語がシステム ログに表示されます。

```csharp
UO.Alarm();
```

<a name="uo-alarm-2体力が低下したときに警告する---スクリプト関数"></a>
#### 2。体力が低下したときに警告する - スクリプト関数

**引数と実行の流れ：**

- Alarm にはテキスト オプションがありません。 Life は数値 HP を返します。 Print に理由の明確な説明を追加します。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Life() < 30))
    {
        UO.Alarm();
        UO.Print("Health is below 30");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-alarm-3マーク検索結果---スクリプトクラス"></a>
#### 3。マーク検索結果 - スクリプトクラス

**引数と実行の流れ：**

- 0x0EED - ゴールドタイプ、-1 - 任意の色、backpack - バックパック。 Alarm は、serial が見つかった場合にのみ呼び出されます。このような呼び出しをすぐにループに入れないでください。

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
        var item = UO.FindType(0x0EED, -1, "backpack");
        if (Truth(item != ""))
        {
            UO.Alarm();
            UO.Print("Gold stack found: " + Convert.ToString(item));
        }
        else
        {
            UO.Print("No gold stack in the loaded backpack");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-filterweather"></a>
## UO.FilterWeather

[Українська](UO-Topic-sound-visual-environment#uo-filterweather) · [Русский](RU-UO-Topic-sound-visual-environment#uo-filterweather) · [English](EN-UO-Topic-sound-visual-environment#uo-filterweather) · [Deutsch](DE-UO-Topic-sound-visual-environment#uo-filterweather) · [Français](FR-UO-Topic-sound-visual-environment#uo-filterweather) · [Italiano](IT-UO-Topic-sound-visual-environment#uo-filterweather) · [Español](ES-UO-Topic-sound-visual-environment#uo-filterweather) · [繁體中文](ZH-TW-UO-Topic-sound-visual-environment#uo-filterweather) · [日本語](JA-UO-Topic-sound-visual-environment#uo-filterweather) · [한국어](KO-UO-Topic-sound-visual-environment#uo-filterweather)

<a name="uo-filterweather-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.FilterWeather();
void UO.FilterWeather(object? arg0);
```

クライアント天気フィルターを有効または無効にします。

<a name="uo-filterweather-引数"></a>
### 引数

- `enabled` — オプションの値: 引数を指定しないと、フィルターがオンになります。 0 がオフになり、ゼロ以外の int がオンになります。

<a name="uo-filterweather-戻り値"></a>
### 戻り値

void - 戻り値はありません。

<a name="uo-filterweather-動作"></a>
### 動作

- 正規化されたフラグをランタイム状態に書き込み、マネージャーに渡します。フィルターはクライアントの処理に影響します。サーバー イベントとその他のログ設定は分離されたままになります。

<a name="uo-filterweather-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-filterweather-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.FilterWeather");
UO.FilterWeather();
```

<a name="uo-filterweather-1引数なしで有効にする---直接スクリプト"></a>
#### 1。引数なしで有効にする - 直接スクリプト

**引数と実行の流れ：**

- 引数の数がゼロの場合は、読み取りではなく含めることを意味します。

```csharp
UO.FilterWeather();
```

<a name="uo-filterweather-2オフにする---スクリプト機能"></a>
#### 2。オフにする - スクリプト機能

**引数と実行の流れ：**

- 明示的な 0 はクライアント フィルターをオフにします。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.FilterWeather(0);
    return null;
}
```

<a name="uo-filterweather-3-turn-on-and-then-turn-off---script-class"></a>
#### 3。 Turn On and Then Turn Off - Script Class

**引数と実行の流れ：**

- フィルターがオンになり、明らかにオフ状態に戻ります。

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
        UO.FilterWeather(1);
        UO.FilterWeather(0);
        return null;
    }
}
```

---

<a name="uo-light"></a>
## UO.Light

[Українська](UO-Topic-sound-visual-environment#uo-light) · [Русский](RU-UO-Topic-sound-visual-environment#uo-light) · [English](EN-UO-Topic-sound-visual-environment#uo-light) · [Deutsch](DE-UO-Topic-sound-visual-environment#uo-light) · [Français](FR-UO-Topic-sound-visual-environment#uo-light) · [Italiano](IT-UO-Topic-sound-visual-environment#uo-light) · [Español](ES-UO-Topic-sound-visual-environment#uo-light) · [繁體中文](ZH-TW-UO-Topic-sound-visual-environment#uo-light) · [日本語](JA-UO-Topic-sound-visual-environment#uo-light) · [한국어](KO-UO-Topic-sound-visual-environment#uo-light)

<a name="uo-light-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.Light();
void UO.Light(object? arg0);
```

クライアントの全体的な照明をローカルに設定します。

<a name="uo-light-引数"></a>
### 引数

- `value` — オプションの整数: 0..30、この範囲に限定されます。引数のない形式では 0 を使用します。これは読み取りではなく書き込みです。

<a name="uo-light-戻り値"></a>
### 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

<a name="uo-light-動作"></a>
### 動作

- ExecuteLegacyManualAlias は Arg(0) を渡しますが、不足している引数は 0 です。 SetLight は、Light.Overall および Light.RealOverall に byte の制限値を割り当てます。
- 他のプレイヤーの照明を変更せず、サーバーに要求しません。次のライティング サーバー パッケージで値を置き換えることができます。

<a name="uo-light-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-light-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.Light");
UO.Light();
```

<a name="uo-light-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- クライアントの全体的な照明をローカルに設定します。

```csharp
UO.Light();
```

<a name="uo-light-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- ExecuteLegacyManualAlias は Arg(0) を渡しますが、不足している引数は 0 です。 SetLight は、Light.Overall および Light.RealOverall に byte の制限値を割り当てます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Light(15);
    return null;
}
```

<a name="uo-light-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- 他のプレイヤーの照明を変更せず、サーバーに要求しません。次のライティング サーバー パッケージで値を置き換えることができます。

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
        UO.Light(99);
        UO.Print("Light clamped to 30");
        return null;
    }
}
```

---

<a name="uo-playwav"></a>
## UO.PlayWav

[Українська](UO-Topic-sound-visual-environment#uo-playwav) · [Русский](RU-UO-Topic-sound-visual-environment#uo-playwav) · [English](EN-UO-Topic-sound-visual-environment#uo-playwav) · [Deutsch](DE-UO-Topic-sound-visual-environment#uo-playwav) · [Français](FR-UO-Topic-sound-visual-environment#uo-playwav) · [Italiano](IT-UO-Topic-sound-visual-environment#uo-playwav) · [Español](ES-UO-Topic-sound-visual-environment#uo-playwav) · [繁體中文](ZH-TW-UO-Topic-sound-visual-environment#uo-playwav) · [日本語](JA-UO-Topic-sound-visual-environment#uo-playwav) · [한국어](KO-UO-Topic-sound-visual-environment#uo-playwav)

<a name="uo-playwav-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.PlayWav(object? arg0);
```

ローカルオーディオファイルを再生します。

<a name="uo-playwav-引数"></a>
### 引数

- `file` — オーディオ ファイルへのパス。絶対パスは保持され、相対パスは CUOEnviroment.ExecutablePath から解決されます。拡張子自体はチェックされません。ファイルは SoundEffect.FromStream となります。
- `FileName` — オーディオ ファイルへのパス。絶対パスは保持され、相対パスは CUOEnviroment.ExecutablePath から解決されます。拡張子自体はチェックされません。ファイルは SoundEffect.FromStream となります。

<a name="uo-playwav-戻り値"></a>
### 戻り値

数値フラグ int: 1 - sound.Play() が受け入れられ、0 - ファイルがないか、再生が失敗したか、エラーが捕捉されました。これで再生は終了ではありません。

<a name="uo-playwav-動作"></a>
### 動作

- Bridge はファイルを読み取り用に開き、SoundEffect.FromStream をデコードし、受信したサウンドを制限された _sounds リストに保存し、制限に達すると古いサウンドを削除/破棄します。
- ファイル/エラーが存在しない場合は、メッセージが表示され、結果は 0 となります。このコマンドはサウンドの終了を待たず、ファイルをサーバーに転送しません。

<a name="uo-playwav-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-playwav-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.PlayWav("alert.wav");
UO.Print("PlayWav: " + Convert.ToString(result));
```

<a name="uo-playwav-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- ローカルオーディオファイルを再生します。

```csharp
UO.Print(UO.PlayWav("alert.wav"));
```

<a name="uo-playwav-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- Bridge はファイルを読み取り用に開き、SoundEffect.FromStream をデコードし、受信したサウンドを制限された _sounds リストに保存し、制限に達すると古いサウンドを削除/破棄します。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.PlayWav("C:\\UO Sounds\\alert.wav"));
    return null;
}
```

<a name="uo-playwav-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- ファイル/エラーが存在しない場合は、メッセージが表示され、結果は 0 となります。このコマンドはサウンドの終了を待たず、ファイルをサーバーに転送しません。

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
        var accepted = UO.PlayWav("alert.wav");
        if (Truth(accepted == 0))
        {
            UO.Print("Audio file could not be played");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-setseason"></a>
## UO.SetSeason

[Українська](UO-Topic-sound-visual-environment#uo-setseason) · [Русский](RU-UO-Topic-sound-visual-environment#uo-setseason) · [English](EN-UO-Topic-sound-visual-environment#uo-setseason) · [Deutsch](DE-UO-Topic-sound-visual-environment#uo-setseason) · [Français](FR-UO-Topic-sound-visual-environment#uo-setseason) · [Italiano](IT-UO-Topic-sound-visual-environment#uo-setseason) · [Español](ES-UO-Topic-sound-visual-environment#uo-setseason) · [繁體中文](ZH-TW-UO-Topic-sound-visual-environment#uo-setseason) · [日本語](JA-UO-Topic-sound-visual-environment#uo-setseason) · [한국어](KO-UO-Topic-sound-visual-environment#uo-setseason)

<a name="uo-setseason-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.SetSeason(object? arg0);
```

表示される季節をローカルに変更します。

<a name="uo-setseason-引数"></a>
### 引数

- `season` — int: 0..4; 0 より下の値/4 より上の値は、最も近い境界に制限されます。この番号は、クライアントの列挙型 Season に対応します。

<a name="uo-setseason-戻り値"></a>
### 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

<a name="uo-setseason-動作"></a>
### 動作

- Bridge.SetSeason は _world.ChangeSeason((シーズン)クランプ(シーズン,0,4), -1) を呼び出します。これはクライアントの世界の表示であり、サーバーの季節を変更する要求ではありません。
- サーバーのデータにより、後で季節が再び変更される可能性があります。このコマンドは、地図、サーバーの天気、カレンダーの日付を変更しません。

<a name="uo-setseason-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-setseason-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.SetSeason");
UO.SetSeason(0);
```

<a name="uo-setseason-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- 表示される季節をローカルに変更します。

```csharp
UO.SetSeason(0);
```

<a name="uo-setseason-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- Bridge.SetSeason は _world.ChangeSeason((シーズン)クランプ(シーズン,0,4), -1) を呼び出します。これはクライアントの世界の表示であり、サーバーの季節を変更する要求ではありません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetSeason(4);
    return null;
}
```

<a name="uo-setseason-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- サーバーのデータにより、後で季節が再び変更される可能性があります。このコマンドは、地図、サーバーの天気、カレンダーの日付を変更しません。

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
        UO.SetSeason(99);
        UO.Print("Season clamped to 4");
        return null;
    }
}
```

---

<a name="uo-sound"></a>
## UO.Sound

[Українська](UO-Topic-sound-visual-environment#uo-sound) · [Русский](RU-UO-Topic-sound-visual-environment#uo-sound) · [English](EN-UO-Topic-sound-visual-environment#uo-sound) · [Deutsch](DE-UO-Topic-sound-visual-environment#uo-sound) · [Français](FR-UO-Topic-sound-visual-environment#uo-sound) · [Italiano](IT-UO-Topic-sound-visual-environment#uo-sound) · [Español](ES-UO-Topic-sound-visual-environment#uo-sound) · [繁體中文](ZH-TW-UO-Topic-sound-visual-environment#uo-sound) · [日本語](JA-UO-Topic-sound-visual-environment#uo-sound) · [한국어](KO-UO-Topic-sound-visual-environment#uo-sound)

<a name="uo-sound-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.Sound(object? arg0);
```

サウンドを再生するのは、 ID クライアントのリソースから。

<a name="uo-sound-引数"></a>
### 引数

- `soundId` - int ID リソースサウンド UO; WAV へのパスや期間ではありません。

<a name="uo-sound-戻り値"></a>
### 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

<a name="uo-sound-動作"></a>
### 動作

- ExecuteLegacyManualAlias は Bridge.PlaySound を呼び出します。ここで、RequireGameView("PlaySound").Audio.PlaySound(sound) はゲーム スレッドで実行されます。
- オーディオ付きのグラフィックス ウィンドウが開いている必要があります。エラー GUI が見つからないと通話が終了する場合があります。この void コマンドは再生結果を返しません。ローカル ファイルの場合は、PlayWav を使用します。

<a name="uo-sound-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-sound-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.Sound");
UO.Sound(0x0040);
```

<a name="uo-sound-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- サウンドを再生するのは、 ID クライアントのリソースから。

```csharp
UO.Sound(0x0040);
```

<a name="uo-sound-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- ExecuteLegacyManualAlias は Bridge.PlaySound を呼び出します。ここで、RequireGameView("PlaySound").Audio.PlaySound(sound) はゲーム スレッドで実行されます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var soundId = 0x0040;
    UO.Sound(soundId);
    return null;
}
```

<a name="uo-sound-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- オーディオ付きのグラフィックス ウィンドウが開いている必要があります。エラー GUI が見つからないと通話が終了する場合があります。この Unit コマンドは再生結果を返しません。ローカル ファイルの場合は、PlayWav を使用します。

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
        UO.Sound(0x0040);
        UO.Wait(250);
        UO.Print("Sound request made");
        return null;
    }
}
```

---

<a name="uo-ticksanim"></a>
## UO.TicksAnim

[Українська](UO-Topic-sound-visual-environment#uo-ticksanim) · [Русский](RU-UO-Topic-sound-visual-environment#uo-ticksanim) · [English](EN-UO-Topic-sound-visual-environment#uo-ticksanim) · [Deutsch](DE-UO-Topic-sound-visual-environment#uo-ticksanim) · [Français](FR-UO-Topic-sound-visual-environment#uo-ticksanim) · [Italiano](IT-UO-Topic-sound-visual-environment#uo-ticksanim) · [Español](ES-UO-Topic-sound-visual-environment#uo-ticksanim) · [繁體中文](ZH-TW-UO-Topic-sound-visual-environment#uo-ticksanim) · [日本語](JA-UO-Topic-sound-visual-environment#uo-ticksanim) · [한국어](KO-UO-Topic-sound-visual-environment#uo-ticksanim)

<a name="uo-ticksanim-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.TicksAnim();
```

保存されたマークTicksAnimを読み取ります。

<a name="uo-ticksanim-引数"></a>
### 引数

パラメータはありません。

<a name="uo-ticksanim-戻り値"></a>
### 戻り値

int — ランタイムの開始から 10 分の 1 秒で UO.Timer をマークします。 0 - マークがまだ設定されていない、またはイベントが最初の 10 分の 1 秒以内に発生しました。ミリ秒やカレンダー時間ではありません。

<a name="uo-ticksanim-動作"></a>
### 動作

- フィールド ticksAnim を返します。これは、Morph またはゼロ以外の Move 結果によって更新されます。すべての手動/サーバーアクティビティを自動的に監視するわけではありません。コマンド自体はマークを変更しません。
- UO.Timer() - マークは年齢を 10 分の 1 秒単位で計算します。異なるランタイム間ではマークは比較されません。

<a name="uo-ticksanim-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-ticksanim-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.TicksAnim();
UO.Print("TicksAnim: " + Convert.ToString(result));
```

<a name="uo-ticksanim-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- 保存されたマークTicksAnimを読み取ります。

```csharp
var stamp = UO.TicksAnim();
UO.Print(stamp);
```

<a name="uo-ticksanim-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- フィールド ticksAnim を返します。これは、Morph またはゼロ以外の Move 結果によって更新されます。すべての手動/サーバーアクティビティを自動的に監視するわけではありません。コマンド自体はマークを変更しません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var stamp = UO.TicksAnim();
    var ageTenths = UO.Timer() - stamp;
    UO.Print(ageTenths);
    return null;
}
```

<a name="uo-ticksanim-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- UO.Timer() - マークは年齢を 10 分の 1 秒単位で計算します。異なるランタイム間ではマークは比較されません。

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
        var before = UO.TicksAnim();
        UO.Wait(250);
        var after = UO.TicksAnim();
        UO.Print(before = after);
        return null;
    }
}
```
