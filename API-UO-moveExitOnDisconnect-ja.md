# UO.moveExitOnDisconnect

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

接続が切断されたときに動作を停止/拒否します。

## 正確な構文

```text
UO.moveExitOnDisconnect() -> Any
UO.moveExitOnDisconnect(value:Any) -> Any
```

## パラメーター

- `value` — オプションの新しい値。 0 がオフになり、ゼロ以外の場合は 1 になります。検証を無効にすると、接続せずにサーバー上を移動できなくなります。

## 戻り値

Integer は現在保存されている値です。引数なしの場合は読み取りのみです。引数を指定すると、上記のルールを適用した後の値が返されます。これは設定であり、動きの結果ではありません。

## 動作

- 設定は runtime 状態に保存され、起動時に対応するコマンドによって使用されます。この変更によって、すでに構築されているパスが自動的に上書きされることはありません。
- 正常終了の場合は元の値を返す場合を示します。クラッシュ後、次の回復行は実行されません。
- 通常のクライアント host では、この状態データは manager.GetPersistentState から取得し、同じ世界・プロファイルのスクリプト、チャット、マクロで共有します。単一スクリプト専用ではありません。別プロセスや明示的に独立した InjectionRuntimeState は別状態です。プロファイルの読み込み・消去で置き換わり、保存した serial は現在の世界で確認が必要です。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

接続が切断されたときに動作を停止/拒否します。

登録フォーム:
```text
UO.moveExitOnDisconnect() -> Any
UO.moveExitOnDisconnect(value:Any) -> Any
```

設定は runtime 状態に保存され、起動時に対応するコマンドによって使用されます。この変更によって、すでに構築されているパスが自動的に上書きされることはありません。

テストされたフラグメント C#:
```csharp
case "moveexitondisconnect": if (arguments.Length > 0) state.MoveExitOnDisconnect = Arg(0) != 0 ? 1 : 0; return new InjectionValue(state.MoveExitOnDisconnect);
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

Integer は現在保存されている値です。引数なしの場合は読み取りのみです。引数を指定すると、上記のルールを適用した後の値が返されます。これは設定であり、動きの結果ではありません。


## 使用例

### 設定の読み取り

```vb
# 設定の読み取り
#
# 接続が切断されたときに動作を停止/拒否します。
#
# Integer は現在保存されている値です。引数なしの場合は読み取りのみです。引数の戻り値あり
# ルール適用後の値が高くなります。これは設定であり、動きの結果ではありません。

SUB Main()
    # 引数がないので状態は変わりません。
    # value は、この設定の数値です。

    VAR value = UO.moveExitOnDisconnect()
    UO.Print(STR(value))
END SUB
```

**パラメーターと実行の説明:**

- 引数がないので状態は変わりません。
- value は、この設定の数値です。

### 明示的な値を設定する

```vb
# 明示的な値を設定する
#
# 接続が切断されたときに動作を停止/拒否します。
#
# Integer は現在保存されている値です。引数なしの場合は読み取りのみです。引数の戻り値あり
# ルール適用後の値が高くなります。これは設定であり、動きの結果ではありません。

SUB Main()
    # value=1。 0 がオフになり、ゼロ以外の場合は 1 になります。チェックを無効にすると次に進むことができなくなります
    # 接続されていないサーバー。
    # applied は、目標の達成成功ではなく、保存された値を示します。

    VAR applied = UO.moveExitOnDisconnect(1)
    UO.Print('Applied: ' + STR(applied))
END SUB
```

**パラメーターと実行の説明:**

- value=1。 0 がオフになり、ゼロ以外の場合は 1 になります。検証を無効にすると、接続せずにサーバー上を移動できなくなります。
- applied は、目標の達成成功ではなく、保存された値を示します。

### スクリプトの 1 つのセクションに適用する

```vb
# スクリプトの 1 つのセクションに適用する
#
# 接続が切断されたときに動作を停止/拒否します。
#
# Integer は現在保存されている値です。引数なしの場合は読み取りのみです。引数の戻り値あり
# ルール適用後の値が高くなります。これは設定であり、動きの結果ではありません。

SUB Main()
    # previous は元の設定を保存します。 NewMoveXY は 3000 ミリ秒に制限されます。
    # 最後のコマンドは通常動作復帰後の設定を復元します。

    VAR previous = UO.moveExitOnDisconnect()
    UO.moveExitOnDisconnect(1)
    VAR ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), TRUE, 0, FALSE, 0, 3000)
    UO.moveExitOnDisconnect(previous)
    UO.Print(STR(ok))
END SUB
```

**パラメーターと実行の説明:**

- previous は元の設定を保存します。 NewMoveXY は 3000 ミリ秒に制限されます。
- 最後のコマンドは通常動作復帰後の設定を復元します。

---

[ru](API-UO-moveExitOnDisconnect) · [en](API-UO-moveExitOnDisconnect-en) · [uk](API-UO-moveExitOnDisconnect-uk) · [de](API-UO-moveExitOnDisconnect-de) · [fr](API-UO-moveExitOnDisconnect-fr) · [it](API-UO-moveExitOnDisconnect-it) · [es](API-UO-moveExitOnDisconnect-es) · [zh-tw](API-UO-moveExitOnDisconnect-zh-tw) · [ja](API-UO-moveExitOnDisconnect-ja) · [ko](API-UO-moveExitOnDisconnect-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
