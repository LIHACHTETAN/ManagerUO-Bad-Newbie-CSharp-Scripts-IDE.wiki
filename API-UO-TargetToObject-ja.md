# UO.TargetToObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

すでにアクティブなサーバー ターゲット serial に即座に応答します。

## 正確な構文

```text
UO.TargetToObject(ObjID:Any) -> Unit
```

## パラメーター

- `ObjID` — 項目または文字の Serial/ID、数値または hex/10 進数文字列、self/backpack/lasttarget/lastobject、または保存された名前 AddObject。これはtypeではありません。名前付きオブジェクトを操作する前に、Exists を確認してください。未解決のエイリアスは serial 0 になります。

## 戻り値

Unit - 戻り値はありません。別の回線で電話してください。 true/false、serial、または type としては使用しないでください。互換性のあるフォームのメタデータ Any は、実際の結果 Unit を変更しません。

## 動作

- アクティブなサーバー カーソルがないと、何も行われず、遅延応答も作成されません。事前準備には、WaitTargetObject/WaitTargetTile/WaitTargetXYZ を使用します。
- ローカル ClientRequest* およびその他の callback サイトは、このコマンドでは処理されません。
- サーバーはターゲットが有効かどうかを判断します。 serial がメモリ内にない場合、ID はグラフィックス/座標フィールドがゼロで送信されます。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

すでにアクティブなサーバー ターゲット serial に即座に応答します。

登録フォーム:
```text
UO.TargetToObject(ObjID:Any) -> Unit
```

アクティブなサーバー カーソルがないと、何も行われず、遅延応答も作成されません。事前準備にはWaitTargetObject/WaitTargetTile/WaitTargetXYZを使用してください。

テストされたフラグメント C#:
```csharp
case "targettoobject": bridge.TargetToObject(Arg(0)); return InjectionValue.Unit;
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. TargetToObject

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

ローカル ClientRequest* およびその他の callback サイトは、このコマンドでは処理されません。

テストされたフラグメント C#:
```csharp
public void TargetToObject(int id) => Invoke(() => _world.TargetManager.TargetServerObject(unchecked((uint)id)));
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `TargetToObject`.

Unit - 戻り値はありません。別の回線で電話してください。 true/false、serial、または type としては使用しないでください。互換性のあるフォームのメタデータ Any は、実際の結果 Unit を変更しません。


## 使用例

### オープンサイトへの返信

```vb
# オープンサイトへの返信
#
# すでにアクティブなサーバー ターゲット serial に即座に応答します。
#
# Unit - 戻り値はありません。別の回線で電話してください。 true/falseとしては使用しないでください。
# serial または type。互換性のあるフォームのメタデータ Any は、実際の結果 Unit を変更しません。

SUB Main()
    # パラメーターはキャラクター自体を定義します。
    # 将来のスコープ キューには何も追加されません。

    IF UO.TargetPresent() THEN
        UO.TargetToObject('self')
    END IF
END SUB
```

**パラメーターと実行の説明:**

- パラメーターはキャラクター自体を定義します。
- 将来のスコープ キューには何も追加されません。

### まずは光景を待ちます

```vb
# まずは光景を待ちます
#
# すでにアクティブなサーバー ターゲット serial に即座に応答します。
#
# Unit - 戻り値はありません。別の回線で電話してください。 true/falseとしては使用しないでください。
# serial または type。互換性のあるフォームのメタデータ Any は、実際の結果 Unit を変更しません。

SUB Main()
    # 3000 — ミリ秒単位の最大待機時間。視界から要求されたアクションは実行されなければなりません
    # もっと前に。
    # このコマンドは、サイトが表示された後にのみ呼び出されます。ゲームアクションは終了する可能性があります
    # サーバー障害。

    IF UO.WaitForTarget(3000) THEN
        UO.TargetToObject('self')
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
# すでにアクティブなサーバー ターゲット serial に即座に応答します。
#
# Unit - 戻り値はありません。別の回線で電話してください。 true/falseとしては使用しないでください。
# serial または type。互換性のあるフォームのメタデータ Any は、実際の結果 Unit を変更しません。

SUB Main()
    # CancelTarget は古いスコープを閉じてキューをクリアします。
    # 新しい範囲がなければ、その挑戦は期待を引き起こしません。異なる場合、キュー出力は 0 のままです
    # スクリプトはそれを変更しませんでした。

    UO.CancelTarget()
    UO.TargetToObject('self')
    UO.Print('Queued: ' + STR(UO.IsWaitTargetActive()))
END SUB
```

**パラメーターと実行の説明:**

- CancelTarget は古いスコープを閉じてキューをクリアします。
- 新しい範囲がなければ、その挑戦は期待を引き起こしません。キュー出力は、別のスクリプトによって変更されない限り、0 のままです。

---

[ru](API-UO-TargetToObject) · [en](API-UO-TargetToObject-en) · [uk](API-UO-TargetToObject-uk) · [de](API-UO-TargetToObject-de) · [fr](API-UO-TargetToObject-fr) · [it](API-UO-TargetToObject-it) · [es](API-UO-TargetToObject-es) · [zh-tw](API-UO-TargetToObject-zh-tw) · [ja](API-UO-TargetToObject-ja) · [ko](API-UO-TargetToObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
