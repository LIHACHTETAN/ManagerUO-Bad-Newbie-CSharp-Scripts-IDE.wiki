# UO.TargetToTile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

タイル座標を使用して、すでにアクティブなサーバー ターゲットに即座に応答します。

## 正確な構文

```text
UO.TargetToTile(Tile:Any, X:Any, Y:Any, Z:Any) -> Unit
```

## パラメーター

- `Tile` — Graphic/type タイル、0..65535、serial ではありません。ゼロは、グラフィックスが指定されていない座標ターゲットを示します。
- `X` — 現在のマップ上の世界座標 X、0..65535。これは画面のピクセルやガンプ座標ではありません。
- `x` — 現在のマップ上の世界座標 X、0..65535。これは画面のピクセルやガンプ座標ではありません。
- `Y` — 現在のマップ上の世界座標 Y、0..65535。
- `y` — 現在のマップ上の世界座標 Y、0..65535。
- `Z` — ゲーム ポイントの高さ。ネットワーク target の場合は、-128..127 を使用します。これは床や機器の層ではありません。
- `z` — ゲーム ポイントの高さ。ネットワーク target の場合は、-128..127 を使用します。これは床や機器の層ではありません。

## 戻り値

Unit - 戻り値はありません。別の回線で電話してください。 true/false、serial、または type としては使用しないでください。互換性のあるフォームのメタデータ Any は、実際の結果 Unit を変更しません。

## 動作

- アクティブなサーバー カーソルがないと、何も行われず、遅延応答も作成されません。事前準備には、WaitTargetObject/WaitTargetTile/WaitTargetXYZ を使用します。
- ローカル ClientRequest* およびその他の callback サイトは、このコマンドでは処理されません。
- graphic=0 のターゲットには十字線が必要です。対物照準器は地面を受け入れません。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

タイル座標を使用して、すでにアクティブなサーバー ターゲットに即座に応答します。

登録フォーム:
```text
UO.TargetToTile(Tile:Any, X:Any, Y:Any, Z:Any) -> Unit
```

アクティブなサーバー カーソルがないと、何も行われず、遅延応答も作成されません。事前準備にはWaitTargetObject/WaitTargetTile/WaitTargetXYZを使用してください。

テストされたフラグメント C#:
```csharp
case "targettotile":
                    bridge.TargetToTile(Arg(0), Arg(1), Arg(2), Arg(3)); return InjectionValue.Unit;
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. TargetToTile

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

ローカル ClientRequest* およびその他の callback サイトは、このコマンドでは処理されません。

テストされたフラグメント C#:
```csharp
public void TargetToTile(int type, int x, int y, int z) => Invoke(() =>
        {
            if (_world.TargetManager.IsServerTarget)
                _world.TargetManager.Target((ushort)type, (ushort)x, (ushort)y, (short)z);
        });
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `TargetToTile`.

Unit - 戻り値はありません。別の回線で電話してください。 true/false、serial、または type としては使用しないでください。互換性のあるフォームのメタデータ Any は、実際の結果 Unit を変更しません。


## 使用例

### オープンサイトへの返信

```vb
# オープンサイトへの返信
#
# タイル座標を使用して、すでにアクティブなサーバー ターゲットに即座に応答します。
#
# Unit - 戻り値はありません。別の回線で電話してください。 true/falseとしては使用しないでください。
# serial または type。互換性のあるフォームのメタデータ Any は、実際の結果 Unit を変更しません。

SUB Main()
    # パラメータは実際の点の例を設定します。座標と graphic を目的の値に置き換えます。
    # 将来のスコープ キューには何も追加されません。

    IF UO.TargetPresent() THEN
        UO.TargetToTile(0x0CCA, 1445, 1690, 0)
    END IF
END SUB
```

**パラメーターと実行の説明:**

- パラメータは実際の点の例を設定します。座標と graphic を目的の値に置き換えます。
- 将来のスコープ キューには何も追加されません。

### まずは光景を待ちます

```vb
# まずは光景を待ちます
#
# タイル座標を使用して、すでにアクティブなサーバー ターゲットに即座に応答します。
#
# Unit - 戻り値はありません。別の回線で電話してください。 true/falseとしては使用しないでください。
# serial または type。互換性のあるフォームのメタデータ Any は、実際の結果 Unit を変更しません。

SUB Main()
    # 3000 — ミリ秒単位の最大待機時間。視界から要求されたアクションは実行されなければなりません
    # もっと前に。
    # このコマンドは、サイトが表示された後にのみ呼び出されます。ゲームアクションは終了する可能性があります
    # サーバー障害。

    IF UO.WaitForTarget(3000) THEN
        UO.TargetToTile(0x0CCA, 1445, 1690, 0)
    ELSE
        UO.Print('Target timeout')
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 3000 — ミリ秒単位の最大待機時間。照準を要求したアクションは事前に実行する必要があります。
- このコマンドは、サイトが表示された後にのみ呼び出されます。ゲームのアクションはサーバー障害で終了する可能性があります。

### 遅延応答があるかどうかを確認する

```vb
# 遅延応答があるかどうかを確認する
#
# タイル座標を使用して、すでにアクティブなサーバー ターゲットに即座に応答します。
#
# Unit - 戻り値はありません。別の回線で電話してください。 true/falseとしては使用しないでください。
# serial または type。互換性のあるフォームのメタデータ Any は、実際の結果 Unit を変更しません。

SUB Main()
    # CancelTarget は古いスコープを閉じてキューをクリアします。
    # 新しい範囲がなければ、その挑戦は期待を引き起こしません。異なる場合、キュー出力は 0 のままです
    # スクリプトはそれを変更しませんでした。

    UO.CancelTarget()
    UO.TargetToTile(0x0CCA, 1445, 1690, 0)
    UO.Print('Queued: ' + STR(UO.IsWaitTargetActive()))
END SUB
```

**パラメーターと実行の説明:**

- CancelTarget は古いスコープを閉じてキューをクリアします。
- 新しい範囲がなければ、その挑戦は期待を引き起こしません。キュー出力は、別のスクリプトによって変更されない限り、0 のままです。

---

[ru](API-UO-TargetToTile) · [en](API-UO-TargetToTile-en) · [uk](API-UO-TargetToTile-uk) · [de](API-UO-TargetToTile-de) · [fr](API-UO-TargetToTile-fr) · [it](API-UO-TargetToTile-it) · [es](API-UO-TargetToTile-es) · [zh-tw](API-UO-TargetToTile-zh-tw) · [ja](API-UO-TargetToTile-ja) · [ko](API-UO-TargetToTile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
