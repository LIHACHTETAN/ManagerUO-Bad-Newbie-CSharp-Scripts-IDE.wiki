# UO.moveThroughNPC

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

文字を通過する試みを許可します。

## 正確な構文

```text
UO.moveThroughNPC() -> Any
UO.moveThroughNPC(value:Any) -> Any
```

## パラメーター

- `value` — オプションの新しい値。全体 >=0、マイナスは 0;肯定的な場合はその試みが許可されます。明示的な avoidMobiles 個々のコールの逆方向制限を指定します。

## 戻り値

Integer は現在保存されている値です。引数なしの場合は読み取りのみです。引数を指定すると、上記のルールを適用した後の値が返されます。これは設定であり、動きの結果ではありません。

## 動作

- 設定は runtime 状態に保存され、起動時に対応するコマンドによって使用されます。この変更によって、すでに構築されているパスが自動的に上書きされることはありません。
- 正常終了の場合は元の値を返す場合を示します。クラッシュ後、次の回復行は実行されません。
- デフォルトは1000です。値 0 は、ロードされた文字を障害物として保存します。値 >0 により、それらを通過する試みが許可されます。これは耐久性のしきい値ではありません。値 1 と 1000 には同じモードが含まれます。サーバーへのアクセス禁止は引き続き有効です。
- 通常のクライアント host では、この状態データは manager.GetPersistentState から取得し、同じ世界・プロファイルのスクリプト、チャット、マクロで共有します。単一スクリプト専用ではありません。別プロセスや明示的に独立した InjectionRuntimeState は別状態です。プロファイルの読み込み・消去で置き換わり、保存した serial は現在の世界で確認が必要です。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

文字を通過する試みを許可します。

登録フォーム:
```text
UO.moveThroughNPC() -> Any
UO.moveThroughNPC(value:Any) -> Any
```

設定は runtime 状態に保存され、起動時に対応するコマンドによって使用されます。この変更によって、すでに構築されているパスが自動的に上書きされることはありません。

テストされたフラグメント C#:
```csharp
case "movethroughnpc": if (arguments.Length > 0) state.MoveThroughNpc = Math.Max(0, Arg(0)); return new InjectionValue(state.MoveThroughNpc);
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

Integer は現在保存されている値です。引数なしの場合は読み取りのみです。引数を指定すると、上記のルールを適用した後の値が返されます。これは設定であり、動きの結果ではありません。


## 使用例

### 設定の読み取り

```vb
# 設定の読み取り
#
# 文字を通過する試みを許可します。
#
# Integer は現在保存されている値です。引数なしの場合は読み取りのみです。引数の戻り値あり
# ルール適用後の値が高くなります。これは設定であり、動きの結果ではありません。

SUB Main()
    # 引数がないので状態は変わりません。
    # value は、この設定の数値です。

    VAR value = UO.moveThroughNPC()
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
# 文字を通過する試みを許可します。
#
# Integer は現在保存されている値です。引数なしの場合は読み取りのみです。引数の戻り値あり
# ルール適用後の値が高くなります。これは設定であり、動きの結果ではありません。

SUB Main()
    # value=0。全体 >=0、マイナスは 0;肯定的な場合はその試みが許可されます。明示的な
    # avoidMobiles は、個々のコールの逆方向制限を指定します。
    # applied は、目標の達成成功ではなく、保存された値を示します。

    VAR applied = UO.moveThroughNPC(0)
    UO.Print('Applied: ' + STR(applied))
END SUB
```

**パラメーターと実行の説明:**

- value=0。全体 >=0、マイナスは 0;肯定的な場合はその試みが許可されます。明示的な avoidMobiles 個々のコールの逆方向制限を指定します。
- applied は、目標の達成成功ではなく、保存された値を示します。

### スクリプトの 1 つのセクションに適用する

```vb
# スクリプトの 1 つのセクションに適用する
#
# 文字を通過する試みを許可します。
#
# Integer は現在保存されている値です。引数なしの場合は読み取りのみです。引数の戻り値あり
# ルール適用後の値が高くなります。これは設定であり、動きの結果ではありません。

SUB Main()
    # previous は元の設定を保存します。 NewMoveXY は 3000 ミリ秒に制限されます。
    # 最後のコマンドは通常動作復帰後の設定を復元します。

    VAR previous = UO.moveThroughNPC()
    UO.moveThroughNPC(0)
    VAR ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), TRUE, 0, FALSE, 0, 3000)
    UO.moveThroughNPC(previous)
    UO.Print(STR(ok))
END SUB
```

**パラメーターと実行の説明:**

- previous は元の設定を保存します。 NewMoveXY は 3000 ミリ秒に制限されます。
- 最後のコマンドは通常動作復帰後の設定を復元します。

---

[ru](API-UO-moveThroughNPC) · [en](API-UO-moveThroughNPC-en) · [uk](API-UO-moveThroughNPC-uk) · [de](API-UO-moveThroughNPC-de) · [fr](API-UO-moveThroughNPC-fr) · [it](API-UO-moveThroughNPC-it) · [es](API-UO-moveThroughNPC-es) · [zh-tw](API-UO-moveThroughNPC-zh-tw) · [ja](API-UO-moveThroughNPC-ja) · [ko](API-UO-moveThroughNPC-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
