# UO.Dismount

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

キャラクターが現在マウントされている場合、マウントの解除を要求します。

## 正確な構文

```text
UO.Dismount() -> Unit
```

## パラメーター

引数はありません。

## 戻り値

Unit - 戻り値はありません。別の行として呼び出し、結果を 1/TRUE と比較しないでください。サーバーが応答した後、25 レイヤーを確認します。

## 動作

- このコマンドは、マウス エミュレーションを行わずに、UO (0x06) プロトコル オブジェクトを使用するリクエストを送信します。これは、共通インターフェイス ハンドラー double ～ click をバイパスします。war mode では、リクエストは攻撃に置き換えられません。
- マウントの状態はレイヤー 25 から読み取られます。これはサーバーデータの後に変更されます。コマンドから戻っても、着陸/降車の完了は確認されません。
- 繰り返される mount/dismount リクエストは一時的にマージされます。レイヤーが変更されるか、キャラクターが変更されるか、または 5 秒が経過するまで、新しいリクエストは送信されません。これにより、スクリプト間の重複が防止されます。
- キャラクターが不在、ゲーム外、または死亡したキャラクターの場合、リクエストは送信されません。所有権、空き状況、座席に関する最終ルールはサーバーによって決定されます。
- レイヤー 25 が空の場合、クエリは存在せず、paperdoll は開きません。ユーティリティ boat item と graphic 0x3E96 は、このチームの通常のマウントとしてカウントされません。
- UO.Exec("dismount") は同じハンドラーを呼び出し、同じリプレイ保護を使用します。 dismount 行にパラメータを渡すことはできません。追加の引数を指定するとエラーが発生し、リクエストは送信されません。

### 内部関数: 実行シーケンス

このエンジンの実装については以下で説明します。内部メソッド名は追加の BASIC コマンドではありません。

#### 1. ExecuteLegacyManualAlias

ブランチ Dismount は専用メソッド bridge.Dismount を呼び出します。

共通のUseObject/GameActions.DoubleClickは使用しません。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. Dismount

ゲームストリームのリクエストを一般のBasicMountControllerに転送します。

コントローラーは、プレーヤー、レイヤー、ターゲット、および保留中の以前のリクエストをチェックします。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Dismount`.

#### 3. Request

有効なリクエストの場合、キャラクター/現在のレイヤーと時間を記憶します。

serial を Send_DoubleClick (0x06 パッケージ関数の名前) に渡します。レイヤー自体は変更されません。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/BasicMountController.cs`; функция `Request`.

以下の待機例は時間制限があり、監視可能な状態をテストします。サーバーが故障する可能性があります。


## 使用例

### 降車要求

```vb
# 降車要求
#
# キャラクターが現在マウントされている場合、マウントの解除を要求します。
#
# Unit - 戻り値はありません。別の行として呼び出し、結果を 1/TRUE と比較しないでください。サーバーが応答した後、25 レイヤーを確認します。

SUB Main()
    # パラメータはありません。戻り値もありません。

    # 25 レイヤーが空の場合、コマンドは何も送信しません。
    UO.Dismount()
END SUB
```

**パラメーターと実行の説明:**

- パラメータはありません。戻り値もありません。

### リクエスト前にマウントアイテムの可用性を確認してください

```vb
# リクエスト前にマウントアイテムの可用性を確認してください
#
# キャラクターが現在マウントされている場合、マウントの解除を要求します。
#
# Unit - 戻り値はありません。別の行として呼び出し、結果を 1/TRUE と比較しないでください。サーバーが応答した後、25 レイヤーを確認します。

SUB Main()
    # ridden - レイヤー アイテムの ID。Mount を再度呼び出す対象ではありません。 Dismount は引数を取りません。

    # ridden - レイヤー アイテムの ID。Mount を再度呼び出す対象ではありません。 Dismount は引数を取りません。
    VAR ridden = UO.ObjAtLayer(25)
    IF ridden = 0 THEN
        UO.Print("No loaded mount layer")
        RETURN
    END IF
    UO.Print("Mounted item ID: " + CStr(ridden))
    UO.Dismount()
END SUB
```

**パラメーターと実行の説明:**

- ridden - レイヤー アイテムの ID。Mount を再度呼び出す対象ではありません。 Dismount は引数を取りません。

### 完全空層待ち機能

```vb
# 完全空層待ち機能
#
# キャラクターが現在マウントされている場合、マウントの解除を要求します。
#
# Unit - 戻り値はありません。別の行として呼び出し、結果を 1/TRUE と比較しないでください。サーバーが応答した後、25 レイヤーを確認します。

SUB Main()
    # レイヤーがすでに空であるか、想定内で空になった場合、Helper は TRUE を返します。送信されるリクエストは 1 つだけです。
    # これは、UO.Dismount の戻り値ではなく、サーバー応答後のクライアント状態のチェックです。

    # レイヤーがすでに空であるか、想定内で空になった場合、Helper は TRUE を返します。送信されるリクエストは 1 つだけです。
    VAR dismounted = TryDismount()
    UO.Print("Mount layer empty: " + CStr(dismounted))
END SUB

FUNCTION TryDismount()
    IF UO.ObjAtLayer(25) = 0 THEN
        RETURN TRUE
    END IF
    UO.Dismount()
    VAR attempts = 0
    WHILE attempts < 20
        IF UO.ObjAtLayer(25) = 0 THEN
            RETURN TRUE
        END IF
        WAIT(50)
        attempts = attempts + 1
    WEND
    RETURN FALSE
END FUNCTION
```

**パラメーターと実行の説明:**

- レイヤーがすでに空であるか、想定内で空になった場合、Helper は TRUE を返します。送信されるリクエストは 1 つだけです。
- これは、UO.Dismount の戻り値ではなく、サーバー応答後のクライアント状態のチェックです。

---

[ru](API-UO-Dismount) · [en](API-UO-Dismount-en) · [uk](API-UO-Dismount-uk) · [de](API-UO-Dismount-de) · [fr](API-UO-Dismount-fr) · [it](API-UO-Dismount-it) · [es](API-UO-Dismount-es) · [zh-tw](API-UO-Dismount-zh-tw) · [ja](API-UO-Dismount-ja) · [ko](API-UO-Dismount-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
