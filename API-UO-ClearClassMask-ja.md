# UO.ClearClassMask

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

現在のスクリプト runtime の 1 つのカスタム機器ルールまたはすべてのルールを削除します。セットを再構成する前、または一時的な優先順位を無効にする前に役立ちます。

## 正確な構文

```text
UO.ClearClassMask() -> Integer
UO.ClearClassMask(name:Any) -> Integer
```

## パラメーター

- `name` — SetClassMask に渡されるオプションの名前。大文字と小文字は重要ではありません。引数を指定しないと、この runtime のすべてのルールが削除されます。これは優先文字列ではありません。"mage|tank" はここでは許可されません。一度に 1 つずつ削除するか、引数なしで呼び出します。

## 戻り値

Integer — 削除されたルールの数。名前 1 は削除を意味し、0 - そのようなルールはありませんでした。ブール値フラグではなく、引数なしで 0..N を返します。したがって、全体の結果を true ではなく、 > 0 と比較してください。

## 動作

- すでに送信された攻撃はキャンセルされず、スクリプトも停止されません。キャラクターの装備は変更されません。
- 削除後、名前は次の AttackNearest には不明なままになります。 classMask からも削除するか、再度登録してください。不明な名前はすべての選択をブロックします。
- 他の人の runtime とそのルールは影響を受けません。クラスを使用しない通常の検索の場合は、空の必須衣類セットではなく、classMask=-1 を使用します。

### 内部関数: 実行シーケンス

このエンジンの実装については以下で説明します。内部メソッド名は追加の BASIC コマンドではありません。

#### 1. ClearClassMask

エントリを削除するか、ロックされているこの runtime の辞書をクリアします。

削除されたレコードの数を返します。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs`; функция `ClearClassMask`.

すでに進行中の選択ルールのスナップショットは変更されません。次の呼び出しでは新しいセットが表示されます。


## 使用例

### 一時クラスを削除し、残りのクラスを使用します

```vb
SUB Main()
    UO.SetClassMask("временный", 0x13B2)
    UO.SetClassMask("основной", 0x1415)
    UO.ClearClassMask("временный")
    # 行には削除された名前は含まれなくなります。
    VAR enemy = UO.AttackNearest(5, 10, -1, 8, true, -1, "основной", true, true)
    IF enemy <> 0 THEN
        UO.AddObject("main_enemy", enemy)
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 除去しても武器が切り替わったり、戦闘が終了したりすることはありません。さらなる分類を変更するだけです。

### 別のタスクのすべてのルールを再作成する

```vb
SUB Main()
    # この runtime のみ古いルールを削除し、新しいルールを作成します。
    UO.SetClassMask("старый_набор", 0x13B2)
    VAR removed = UO.ClearClassMask()
    UO.SetClassMask("новый_набор", 0x0F50)
    VAR enemy = UO.AttackNearest(5, 8, -1, 4, true, -1, "новый_набор", true, true)
    IF enemy <> 0 THEN
        UO.AddObject("new_enemy", enemy)
    END IF
END SUB
```

**パラメーターと実行の説明:**

- removed — 削除されたルールの数。新しいセットは、クライアントを再起動せずに、同じ runtime 内に作成されます。

### ルールをリセットし、通常の最も近いターゲットに移動します

```vb
SUB Main()
    # リセットしても古い攻撃はキャンセルされません。それは将来の選択に影響を与えます。
    UO.SetClassMask("по_одежде", 0x13C4)
    UO.ClearClassMask()
    VAR classes = -1 # 衣類フィルターを明示的に無効にします。
    VAR enemy = UO.AttackNearest(5, 5, -1, 4, true, -1, classes, true, true)
    IF enemy <> 0 THEN
        UO.AddObject("enemy_without_classes", enemy)
    END IF
END SUB
```

**パラメーターと実行の説明:**

- リモート名を渡さないでください。結果は 0 になります。 -1 は衣服のみを無効にします。他のフィルターは引き続き機能します。

---

[ru](API-UO-ClearClassMask) · [en](API-UO-ClearClassMask-en) · [uk](API-UO-ClearClassMask-uk) · [de](API-UO-ClearClassMask-de) · [fr](API-UO-ClearClassMask-fr) · [it](API-UO-ClearClassMask-it) · [es](API-UO-ClearClassMask-es) · [zh-tw](API-UO-ClearClassMask-zh-tw) · [ja](API-UO-ClearClassMask-ja) · [ko](API-UO-ClearClassMask-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
