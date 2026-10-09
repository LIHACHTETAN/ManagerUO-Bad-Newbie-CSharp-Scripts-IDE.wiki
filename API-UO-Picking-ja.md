# UO.Picking

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

クライアントのカーソルが選択されたアイテムによって占められているかどうかを確認します。

## 正確な構文

```text
UO.Picking() -> Integer
```

## パラメーター

引数はありません。

## 戻り値

Integer 1 — ItemHold.Enabled がインストールされています。 0 - インストールされていません。これはクライアントの状態であり、ID やサーバーの配信確認ではありません。マウスまたは他のスクリプトによって選択されたオブジェクトが考慮されます。

論理的な結果です。1 = TRUE、0 = FALSE。VAR result = command(...) で保存した後は IF result = TRUE THEN または IF result = 1 THEN、否定時は IF result = FALSE THEN または IF result = 0 THEN と書けます。TRUE/FALSE に引用符は付けません。一度呼び出して保存してください。再呼び出しは動作を繰り返したり、変更後の状態を読んだりする場合があります。

## 動作

- 読み取りではオブジェクトを拾ったり落としたりしません。
- 自分自身の転送については、結果 Drag/DragItem も確認してください。他の誰かのビジーカーソルは、目的のアイテムが正常に取得されたことを意味するものではありません。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. Picking

クライアントのカーソルが選択されたアイテムによって占められているかどうかを確認します。

登録フォーム:
```text
UO.Picking() -> Integer
```

読み取りではオブジェクトを拾ったり落としたりしません。

テストされたフラグメント C#:
```csharp
public int Picking() => bridge.Picking();
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `Picking`.

#### 2. Picking

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

自分自身の転送については、結果 Drag/DragItem も確認してください。他の誰かのビジーカーソルは、目的のアイテムが正常に取得されたことを意味するものではありません。

テストされたフラグメント C#:
```csharp
public int Picking() => Invoke(() => Client.UO.World.ItemHold.Enabled ? 1 : 0);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `Picking`.

Integer 1 — ItemHold.Enabled がインストールされています。 0 - インストールされていません。これはクライアントの状態であり、ID やサーバーの配信確認ではありません。マウスまたは他のスクリプトによって選択されたオブジェクトが考慮されます。


## 使用例

### ステータスを表示

```vb
# ステータスを表示
#
# クライアントのカーソルが選択されたアイテムによって占められているかどうかを確認します。
#
# Integer 1 — ItemHold.Enabled がインストールされています。 0 - インストールされていません。これはクライアントの状態であり、ID ではなく、
# サーバー配信確認。マウスまたは他のスクリプトによって選択されたオブジェクトが考慮されます。

SUB Main()
    # 議論はありません。
    # 1 または 0 を出力します。

    UO.Print(STR(UO.Picking()))
END SUB
```

**パラメーターと実行の説明:**

- 議論はありません。
- 1 または 0 を出力します。

### 握る前に手がふさがっているか確認してください

```vb
# 握る前に手がふさがっているか確認してください
#
# クライアントのカーソルが選択されたアイテムによって占められているかどうかを確認します。
#
# Integer 1 — ItemHold.Enabled がインストールされています。 0 - インストールされていません。これはクライアントの状態であり、ID ではなく、
# サーバー配信確認。マウスまたは他のスクリプトによって選択されたオブジェクトが考慮されます。

SUB Main()
    # 1 つの引数 Drag はスタック全体を意味し、timeout=0 となります。
    # Picking はクライアントの共有カーソルをチェックします。 2 つの独立した移行を同時に実行しないでください。

    IF UO.Picking() = 0 THEN
        IF UO.Drag('loot') THEN
            VAR dropped = UO.DropItem('backpack', -1, -1, 0)
        END IF
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 1 つの引数 Drag はスタック全体を意味し、timeout=0 となります。
- Picking はクライアントの共有カーソルをチェックします。 2 つの独立した移行を同時に実行しないでください。

### 制限付きで空きカーソルを待つ

```vb
# 制限付きで空きカーソルを待つ
#
# クライアントのカーソルが選択されたアイテムによって占められているかどうかを確認します。
#
# Integer 1 — ItemHold.Enabled がインストールされています。 0 - インストールされていません。これはクライアントの状態であり、ID ではなく、
# サーバー配信確認。マウスまたは他のスクリプトによって選択されたオブジェクトが考慮されます。

SUB Main()
    # チェックは、50 ミリ秒の休止を挟んで最大 20 回繰り返されます。
    # このコマンドはカーソルを解放したり、他の人の移動をキャンセルしたりしません。

    VAR tries = 0
    WHILE UO.Picking() AND tries < 20
        WAIT(50)
        tries = tries + 1
    WEND
    IF UO.Picking() THEN
        UO.Print('Cursor is still occupied')
    END IF
END SUB
```

**パラメーターと実行の説明:**

- チェックは、50 ミリ秒の休止を挟んで最大 20 回繰り返されます。
- このコマンドはカーソルを解放したり、他の人の移動をキャンセルしたりしません。

---

[ru](API-UO-Picking) · [en](API-UO-Picking-en) · [uk](API-UO-Picking-uk) · [de](API-UO-Picking-de) · [fr](API-UO-Picking-fr) · [it](API-UO-Picking-it) · [es](API-UO-Picking-es) · [zh-tw](API-UO-Picking-zh-tw) · [ja](API-UO-Picking-ja) · [ko](API-UO-Picking-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
