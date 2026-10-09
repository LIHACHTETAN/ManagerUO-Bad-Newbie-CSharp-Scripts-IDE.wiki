# UO.Mount

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

選択したマウント/アイテムのマウントを要求します。

## 正確な構文

```text
UO.Mount() -> Unit
UO.Mount(mount:Any) -> Unit
```

## パラメーター

- `mount` — オプションの serial ターゲット。引数なしでは、LastTarget が取得されます。これは graphic/type ではなく、ID です。ライブ mobile はロードされ、1 セル以内に配置される必要があります。アイテムはキャラクターのインベントリ内にある必要があります (例: ethereal mount)。インベントリ内の任意のアイテムがマウント可能になることはありません。サーバーが決定します。

## 戻り値

Unit - 戻り値はありません。別の行として呼び出し、結果を 1/TRUE と比較しないでください。サーバーが応答した後、25 レイヤーを確認します。

## 動作

- このコマンドは、マウス エミュレーションを行わずに、UO (0x06) プロトコル オブジェクトを使用するリクエストを送信します。これは、共通インターフェイス ハンドラー double ～ click をバイパスします。war mode では、リクエストは攻撃に置き換えられません。
- マウントの状態はレイヤー 25 から読み取られます。これはサーバーデータの後に変更されます。コマンドから戻っても、着陸/降車の完了は確認されません。
- 繰り返される mount/dismount リクエストは一時的にマージされます。レイヤーが変更されるか、キャラクターが変更されるか、または 5 秒が経過するまで、新しいリクエストは送信されません。これにより、スクリプト間の重複が防止されます。
- キャラクターが不在、ゲーム外、または死亡したキャラクターの場合、リクエストは送信されません。所有権、空き状況、座席に関する最終ルールはサーバーによって決定されます。
- キャラクターがすでにマウントされている場合、ターゲットが 0/self である場合、破壊されている場合、死亡している場合、または指定された条件下で利用できない場合、リクエストは送信されません。地面にあるオブジェクトは拒否されます。

### 内部関数: 実行シーケンス

このエンジンの実装については以下で説明します。内部メソッド名は追加の BASIC コマンドではありません。

#### 1. ExecuteLegacyManualAlias

ブランチ Mount は専用メソッド bridge.Mount を呼び出します。

共通のUseObject/GameActions.DoubleClickは使用しません。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. Mount

ゲームストリームのリクエストを一般のBasicMountControllerに転送します。

コントローラーは、プレーヤー、レイヤー、ターゲット、および保留中の以前のリクエストをチェックします。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Mount`.

#### 3. Request

有効なリクエストの場合、キャラクター/現在のレイヤーと時間を記憶します。

serial を Send_DoubleClick (0x06 パッケージ関数の名前) に渡します。レイヤー自体は変更されません。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/BasicMountController.cs`; функция `Request`.

以下の待機例は時間制限があり、監視可能な状態をテストします。サーバーが故障する可能性があります。


## 使用例

### パラメータなしで lasttarget に着陸

```vb
# パラメータなしで lasttarget に着陸
#
# 選択したマウント/アイテムのマウントを要求します。
#
# Unit - 戻り値はありません。別の回線で呼び出し、結果を比較しないでください
# 1/TRUE。サーバーが応答した後、25 レイヤーを確認します。

SUB Main()
    # 引数なし: LastTarget が使用されます。 Print はサーバーの同意を確認しません。

    # まず、マウントをゲーム target として選択します。
    IF lasttarget = 0 THEN
        UO.Print("Mount target not selected")
        RETURN
    END IF
    UO.Mount()
    UO.Print("Mount request processed locally")
END SUB
```

**パラメーターと実行の説明:**

- 引数なし: LastTarget が使用されます。 Print はサーバーの同意を確認しません。

### 明示的な ID を渡してレイヤーをチェックする

```vb
# 明示的な ID を渡してレイヤーをチェックする
#
# 選択したマウント/アイテムのマウントを要求します。
#
# Unit - 戻り値はありません。別の回線で呼び出し、結果を比較しないでください
# 1/TRUE。サーバーが応答した後、25 レイヤーを確認します。

SUB Main()
    # mount=target、数字 25 は独自のキャラクター レイヤーを指します。すでに乗車している場合は新規リクエスト
    # 必要ありません。

    VAR target = lasttarget
    IF target = 0 THEN
        RETURN
    END IF
    IF UO.ObjAtLayer(25) = 0 THEN
        UO.Mount(target)
    END IF
END SUB
```

**パラメーターと実行の説明:**

- mount=target、数字 25 は独自のキャラクター レイヤーを指します。すでにご乗車されている場合は、新たなお申込みは不要です。

### 待ち時間を制限しながら全機能を搭載

```vb
# 待ち時間を制限しながら全機能を搭載
#
# 選択したマウント/アイテムのマウントを要求します。
#
# Unit - 戻り値はありません。別の回線で呼び出し、結果を比較しないでください
# 1/TRUE。サーバーが応答した後、25 レイヤーを確認します。

SUB Main()
    # target - ID ターゲット。 1 つのリクエストで、20 まで 50 ミリ秒待機します。 TRUE/FALSE は、
    # helper、UO.Mount 自体は Unit を返します。
    # FALSE は、レイヤーがこの期間内に表示されなかったことを意味します。サーバーの応答が遅れる可能性は依然としてあります。

    VAR mounted = TryMount(lasttarget)
    UO.Print("Mounted within one second: " + CStr(mounted))
END SUB

FUNCTION TryMount(target)
    IF UO.ObjAtLayer(25) <> 0 THEN
        RETURN TRUE
    END IF
    IF target = 0 THEN
        RETURN FALSE
    END IF
    UO.Mount(target)
    VAR attempts = 0
    WHILE attempts < 20
        IF UO.ObjAtLayer(25) <> 0 THEN
            RETURN TRUE
        END IF
        WAIT(50)
        attempts = attempts + 1
    WEND
    RETURN FALSE
END FUNCTION
```

**パラメーターと実行の説明:**

- target - ID ターゲット。 1 つのリクエストで、20 まで 50 ミリ秒待機します。 TRUE/FALSE は helper を返し、UO.Mount 自体は Unit を返します。
- FALSE は、レイヤーがこの期間内に表示されなかったことを意味します。サーバーの応答が遅れる可能性は依然としてあります。

---

[ru](API-UO-Mount) · [en](API-UO-Mount-en) · [uk](API-UO-Mount-uk) · [de](API-UO-Mount-de) · [fr](API-UO-Mount-fr) · [it](API-UO-Mount-it) · [es](API-UO-Mount-es) · [zh-tw](API-UO-Mount-zh-tw) · [ja](API-UO-Mount-ja) · [ko](API-UO-Mount-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
