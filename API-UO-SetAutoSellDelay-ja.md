# UO.SetAutoSellDelay

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

自動販売遅延を設定し、現在のプロファイルを保存します。

## 正確な構文

```text
UO.SetAutoSellDelay(Value:Any) -> Unit
```

## パラメーター

- `Value` — 必要なミリ秒数。負の値は 0 に制限され、65535 より大きい値は数値 65535 に制限されます。 0 は追加の遅延を無効にしますが、自動取引自体は無効にしません。

## 戻り値

Unit - 戻り値はありません。別の行で呼び出してから、GetAutoSellDelay() を使用して有効な設定を読み取ります。プロファイルがない場合、setter は何も保存しません。この状態の getter は標準の 3 ミリ秒を与えます。

## 動作

- この設定は現在のプロファイルの一般的なものです。別のスクリプトまたは UI での変更は、次回読み取られたときに表示されます。ゼロは有効な設定ですが、データが欠落していることを示すものではなく、古いスクリプト キャッシュを返す理由にもなりません。
- デフォルト値は 3 ミリ秒です。自動操作を送信した後、マネージャーは次に許可される操作の時間を設定します。先に到着したベンダー リストは、このパスでは処理されません。 getter は待機をトリガーせず、売買自体を送信しません。
- これは、MassMove、Drag/Drop、または手動取引に対する遅延ではありません。新しい値は、次の遅延をスケジュールするときに適用されます。すでに割り当てられているモーメントは再計算されません。
- プライマリディレクトリ:  および 
- 通常のクライアント host では、この状態データは manager.GetPersistentState から取得し、同じ世界・プロファイルのスクリプト、チャット、マクロで共有します。単一スクリプト専用ではありません。別プロセスや明示的に独立した InjectionRuntimeState は別状態です。プロファイルの読み込み・消去で置き換わり、保存した serial は現在の世界で確認が必要です。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

自動販売遅延を設定し、現在のプロファイルを保存します。

登録フォーム:
```text
UO.SetAutoSellDelay(Value:Any) -> Unit
```

この設定は現在のプロファイルの一般的なものです。別のスクリプトまたは UI での変更は、次回読み取られたときに表示されます。ゼロは有効な設定ですが、データが欠落していることを示すものではなく、古いスクリプト キャッシュを返す理由にもなりません。

テストされたフラグメント C#:
```csharp
case "setautoselldelay":
                    state.AutoSellDelay = Math.Max(0, Arg(0));
                    bridge.SetAutoSellDelay(state.AutoSellDelay);
                    return InjectionValue.Unit;
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. SetAutoSellDelay

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

デフォルト値は 3 ミリ秒です。自動操作を送信した後、マネージャーは次に許可される操作の時間を設定します。先に到着したベンダー リストは、このパスでは処理されません。 getter は待機をトリガーせず、売買自体を送信しません。

テストされたフラグメント C#:
```csharp
public void SetAutoSellDelay(int value) => Invoke(() =>
        {
            if (ProfileManager.CurrentProfile == null) return;
            ProfileManager.CurrentProfile.BackNewbieAutoSellDelay = Math.Clamp(value, 0, ushort.MaxValue);
            ProfileManager.SaveCurrentProfile();
        });
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `SetAutoSellDelay`.

Unit - 戻り値はありません。別の行で呼び出してから、GetAutoSellDelay() を使用して有効な設定を読み取ります。プロファイルがない場合、setter は何も保存しません。この状態の getter は標準の 3 ミリ秒を与えます。


## 使用例

### 設定間隔 350 ミリ秒

```vb
# 設定間隔 350 ミリ秒
#
# 自動販売遅延を設定し、現在のプロファイルを保存します。
#
# Unit - 戻り値はありません。別の回線に電話してから使用してください
# GetAutoSellDelay() を使用して現在の設定を読み取ります。 setter プロファイルがない場合は何もありません
# 節約します。この状態の getter は標準の 3 ミリ秒を与えます。

SUB Main()
    # Value=350 - 許可される自動操作間のミリ秒。
    # 設定は現在のプロファイルに保存され、他のスクリプトから参照できるようになります。

    UO.SetAutoSellDelay(350)
    UO.Print(STR(UO.GetAutoSellDelay()))
END SUB
```

**パラメーターと実行の説明:**

- Value=350 - 許可される自動操作間のミリ秒。
- 設定は現在のプロファイルに保存され、他のスクリプトから参照できるようになります。

### 追加の遅延を削除する

```vb
# 追加の遅延を削除する
#
# 自動販売遅延を設定し、現在のプロファイルを保存します。
#
# Unit - 戻り値はありません。別の回線に電話してから使用してください
# GetAutoSellDelay() を使用して現在の設定を読み取ります。 setter プロファイルがない場合は何もありません
# 節約します。この状態の getter は標準の 3 ミリ秒を与えます。

SUB Main()
    # Value=0 には独立した意味があります。以前のゼロ以外の値には置き換えられません。
    # 遅延だけが変わります。ルール、リスト、一般的な自動売買スイッチを設定
    # 別に。

    UO.SetAutoSellDelay(0)
    VAR actual = UO.GetAutoSellDelay()
    IF actual = 0 THEN
        UO.Print('Delay disabled')
    END IF
END SUB
```

**パラメーターと実行の説明:**

- Value=0 には独立した意味があります。以前のゼロ以外の値には置き換えられません。
- 遅延だけが変わります。ルール、リスト、一般的な自動売買スイッチは別途設定されます。

### 計算値を適用する

```vb
# 計算値を適用する
#
# 自動販売遅延を設定し、現在のプロファイルを保存します。
#
# Unit - 戻り値はありません。別の回線に電話してから使用してください
# GetAutoSellDelay() を使用して現在の設定を読み取ります。 setter プロファイルがない場合は何もありません
# 節約します。この状態の getter は標準の 3 ミリ秒を与えます。

SUB Main()
    # requested=70000 が最大値を超えています。 applied は、setter の制限後のプロファイルを読み取ります。
    # プロファイルがロードされると、結果は 65535 になります。標準の遅延に戻すには、明示的に呼び出します。
    # setterと3。

    VAR requested = 70000
    UO.SetAutoSellDelay(requested)
    VAR applied = UO.GetAutoSellDelay()
    UO.Print('Requested: ' + STR(requested))
    UO.Print('Applied: ' + STR(applied))
END SUB
```

**パラメーターと実行の説明:**

- requested=70000 が最大値を超えています。 applied は、setter の制限後のプロファイルを読み取ります。
- プロファイルがロードされると、結果は 65535 になります。標準の遅延に戻すには、3 を使用して setter を明示的に呼び出します。

---

[ru](API-UO-SetAutoSellDelay) · [en](API-UO-SetAutoSellDelay-en) · [uk](API-UO-SetAutoSellDelay-uk) · [de](API-UO-SetAutoSellDelay-de) · [fr](API-UO-SetAutoSellDelay-fr) · [it](API-UO-SetAutoSellDelay-it) · [es](API-UO-SetAutoSellDelay-es) · [zh-tw](API-UO-SetAutoSellDelay-zh-tw) · [ja](API-UO-SetAutoSellDelay-ja) · [ko](API-UO-SetAutoSellDelay-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
