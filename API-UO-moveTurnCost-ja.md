# UO.moveTurnCost

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

経路を見つける際に方向を変更すると追加コストがかかります。

## 正確な構文

```text
UO.moveTurnCost() -> Any
UO.moveTurnCost(value:Any) -> Any
```

## パラメーター

- `value` — オプションの新しい値。全体 >=0、マイナスは 0。これはルートの重みであり、ミリ秒ではありません。直接ステップのコストです。 10、 対角線 14, これはターンごとに加算されます。

## 戻り値

Integer は現在保存されている値です。引数なしの場合は読み取りのみです。引数を指定すると、上記のルールを適用した後の値が返されます。これは設定であり、動きの結果ではありません。

## 動作

- 設定は runtime 状態に保存され、起動時に対応するコマンドによって使用されます。この変更によって、すでに構築されているパスが自動的に上書きされることはありません。
- 正常終了の場合は元の値を返す場合を示します。クラッシュ後、次の回復行は実行されません。
- 通常のクライアント host では、この状態データは manager.GetPersistentState から取得し、同じ世界・プロファイルのスクリプト、チャット、マクロで共有します。単一スクリプト専用ではありません。別プロセスや明示的に独立した InjectionRuntimeState は別状態です。プロファイルの読み込み・消去で置き換わり、保存した serial は現在の世界で確認が必要です。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

経路を見つける際に方向を変更すると追加コストがかかります。

登録フォーム:
```text
UO.moveTurnCost() -> Any
UO.moveTurnCost(value:Any) -> Any
```

設定は runtime 状態に保存され、起動時に対応するコマンドによって使用されます。この変更によって、すでに構築されているパスが自動的に上書きされることはありません。

テストされたフラグメント C#:
```csharp
case "moveturncost": if (arguments.Length > 0) state.MoveTurnCost = Math.Max(0, Arg(0)); return new InjectionValue(state.MoveTurnCost);
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

Integer は現在保存されている値です。引数なしの場合は読み取りのみです。引数を指定すると、上記のルールを適用した後の値が返されます。これは設定であり、動きの結果ではありません。


## 使用例

### 設定の読み取り

```vb
# 設定の読み取り
#
# 経路を見つける際に方向を変更すると追加コストがかかります。
#
# Integer は現在保存されている値です。引数なしの場合は読み取りのみです。引数の戻り値あり
# ルール適用後の値が高くなります。これは設定であり、動きの結果ではありません。

SUB Main()
    # 引数がないので状態は変わりません。
    # value は、この設定の数値です。

    VAR value = UO.moveTurnCost()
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
# 経路を見つける際に方向を変更すると追加コストがかかります。
#
# Integer は現在保存されている値です。引数なしの場合は読み取りのみです。引数の戻り値あり
# ルール適用後の値が高くなります。これは設定であり、動きの結果ではありません。

SUB Main()
    # value=14。全体 >=0、マイナスは 0。これはルートの重みであり、ミリ秒ではありません: ストレートステップ
    # コストは10、対角線は14で、これはターンごとに加算されます。
    # applied は、目標の達成成功ではなく、保存された値を示します。

    VAR applied = UO.moveTurnCost(14)
    UO.Print('Applied: ' + STR(applied))
END SUB
```

**パラメーターと実行の説明:**

- value=14。全体 >=0、マイナスは 0。これはルートの重みであり、ミリ秒ではありません。直接ステップのコストです。 10、 対角線 14, これはターンごとに加算されます。
- applied は、目標の達成成功ではなく、保存された値を示します。

### スクリプトの 1 つのセクションに適用する

```vb
# スクリプトの 1 つのセクションに適用する
#
# 経路を見つける際に方向を変更すると追加コストがかかります。
#
# Integer は現在保存されている値です。引数なしの場合は読み取りのみです。引数の戻り値あり
# ルール適用後の値が高くなります。これは設定であり、動きの結果ではありません。

SUB Main()
    # previous は元の設定を保存します。 NewMoveXY は 3000 ミリ秒に制限されます。
    # 最後のコマンドは通常動作復帰後の設定を復元します。

    VAR previous = UO.moveTurnCost()
    UO.moveTurnCost(14)
    VAR ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), TRUE, 0, FALSE, 0, 3000)
    UO.moveTurnCost(previous)
    UO.Print(STR(ok))
END SUB
```

**パラメーターと実行の説明:**

- previous は元の設定を保存します。 NewMoveXY は 3000 ミリ秒に制限されます。
- 最後のコマンドは通常動作復帰後の設定を復元します。

---

[ru](API-UO-moveTurnCost) · [en](API-UO-moveTurnCost-en) · [uk](API-UO-moveTurnCost-uk) · [de](API-UO-moveTurnCost-de) · [fr](API-UO-moveTurnCost-fr) · [it](API-UO-moveTurnCost-it) · [es](API-UO-moveTurnCost-es) · [zh-tw](API-UO-moveTurnCost-zh-tw) · [ja](API-UO-moveTurnCost-ja) · [ko](API-UO-moveTurnCost-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
