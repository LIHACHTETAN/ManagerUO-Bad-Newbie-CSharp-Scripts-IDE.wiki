# UO.WaitTargetSelf

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

エイリアス self を介して次のサーバー ターゲットへの応答を準備します。

## 正確な構文

```text
UO.WaitTargetSelf() -> Unit
```

## パラメーター

引数はありません。

## 戻り値

Unit - 戻り値はありません。別の回線で電話してください。 true/false、serial、または type としては使用しないでください。互換性のあるフォームのメタデータ Any は、実際の結果 Unit を変更しません。

## 動作

- チームは応答を準備するだけであり、アイテム、スキル、呪文自体は使用しません。次のサーバー ターゲットは、クライアント フレームの処理時に準備されたターゲットを受け取ります。
- 連続した呼び出しにより、共通のクライアント キューが形成されます。オブジェクトと座標ターゲットは一度に 1 つずつ処理されます。ローカル選択ウィンドウ ClientRequest*/Info/コンテナーはそれを消費しません。
- CancelWaitTarget はキューをクリアします。 TerminateAll は完全にクリーンアップします。まだ実行中のプロシージャを停止すると、そのプロシージャ自体の保留中の応答も無効になります。通常、短い手順を完了しても、準備されたターゲットはキャンセルされません。
- 応答の送信は、サーバー上でのアクションを保証するものではありません。オブジェクトの範囲、アクセス可能性、可視性、およびアクション ルールがチェックされます。コントロールするには、ゲーム結果とログを使用します。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. WaitTargetSelf

エイリアス self を介して次のサーバー ターゲットへの応答を準備します。

登録フォーム:
```text
UO.WaitTargetSelf() -> Unit
```

チームは応答を準備するだけであり、アイテム、スキル、呪文自体は使用しません。次のサーバー ターゲットは、クライアント フレームの処理時に準備されたターゲットを受け取ります。

テストされたフラグメント C#:
```csharp
public void WaitTargetSelf() => WaitTargetObject("self");
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `WaitTargetSelf`.

Unit - 戻り値はありません。別の回線で電話してください。 true/false、serial、または type としては使用しないでください。互換性のあるフォームのメタデータ Any は、実際の結果 Unit を変更しません。


## 使用例

### ターゲットを準備する

```vb
# ターゲットを準備する
#
# エイリアス self を介して次のサーバー ターゲットへの応答を準備します。
#
# Unit - 戻り値はありません。別の回線で電話してください。 true/falseとしては使用しないでください。
# serial または type。互換性のあるフォームのメタデータ Any は、実際の結果 Unit を変更しません。

SUB Main()
    # 引数はありません。 selfを使用します。
    # このコマンドはサイトを開いてアクション自体を実行するわけではありません。

    UO.WaitTargetSelf()
END SUB
```

**パラメーターと実行の説明:**

- 引数はありません。 selfを使用します。
- このコマンドはサイトを開いてアクション自体を実行するわけではありません。

### 選択したオブジェクトの存在を確認します

```vb
# 選択したオブジェクトの存在を確認します
#
# エイリアス self を介して次のサーバー ターゲットへの応答を準備します。
#
# Unit - 戻り値はありません。別の回線で電話してください。 true/falseとしては使用しないでください。
# serial または type。互換性のあるフォームのメタデータ Any は、実際の結果 Unit を変更しません。

SUB Main()
    # self は、このスキルのロードされたキャラクターに解決される必要があります。
    # Exists チェックにより、不明なオブジェクトが排除されます。オブジェクトの種類とスキルの有効性を選択する
    # スクリプト条件のままです。

    IF UO.Exists('self') THEN
        UO.CancelWaitTarget()
        UO.WaitTargetSelf()
        UO.UseSkill('Anatomy')
    END IF
END SUB
```

**パラメーターと実行の説明:**

- self は、このスキルのロードされたキャラクターに解決される必要があります。
- Exists チェックにより、不明なオブジェクトが排除されます。オブジェクト タイプの選択とスキルの有効性はスクリプト条件のままです。

### 準備したターゲットをキャンセルする

```vb
# 準備したターゲットをキャンセルする
#
# エイリアス self を介して次のサーバー ターゲットへの応答を準備します。
#
# Unit - 戻り値はありません。別の回線で電話してください。 true/falseとしては使用しないでください。
# serial または type。互換性のあるフォームのメタデータ Any は、実際の結果 Unit を変更しません。

SUB Main()
    # IsWaitTargetActive は応答キューをチェックします。
    # CancelWaitTarget は、すでに開いているカスタム スコープを閉じずに準備を削除します。

    UO.WaitTargetSelf()
    IF UO.IsWaitTargetActive() THEN
        UO.CancelWaitTarget()
    END IF
END SUB
```

**パラメーターと実行の説明:**

- IsWaitTargetActive は応答キューをチェックします。
- CancelWaitTarget は、すでに開いているカスタム スコープを閉じずに準備を削除します。

---

[ru](API-UO-WaitTargetSelf) · [en](API-UO-WaitTargetSelf-en) · [uk](API-UO-WaitTargetSelf-uk) · [de](API-UO-WaitTargetSelf-de) · [fr](API-UO-WaitTargetSelf-fr) · [it](API-UO-WaitTargetSelf-it) · [es](API-UO-WaitTargetSelf-es) · [zh-tw](API-UO-WaitTargetSelf-zh-tw) · [ja](API-UO-WaitTargetSelf-ja) · [ko](API-UO-WaitTargetSelf-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
