# UO.GetParalyzed

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

クライアントが現在把握している mobile の麻痺フラグを読み取ります。

## 正確な構文

```text
UO.GetParalyzed() -> Integer
UO.GetParalyzed(value:Any) -> Integer
```

## パラメーター

- `value` — 省略可能な mobile の serial/ID。整数、16進文字列、self、lasttarget、ほかの標準オブジェクト別名、または AddObject の名前を指定します。graphic/type ではありません。省略時は self。解決できない別名は 0 になり、ターゲットカーソルは開きません。

## 戻り値

Integer Boolean：読み込み済みの mobile に IsParalyzed がある場合は 1 = TRUE。フラグがない、mobile が不明または削除済み、あるいはアイテムの場合は 0 = FALSE。残り時間ではなく、0 でも移動できるとは限りません。

## 動作

- Paralyzed は麻痺フラグを確認します。Is/Get の各別名、GetParalisa、Frozen、GetLocked も同じフラグを読み取ります。
- ローカルデータの照会です。麻痺を与えたり治したりせず、終了を待つことも、サーバーに更新を要求することもありません。
- この判定では value = TRUE、value = 1、IF value は同じ意味です。TRUE/FALSE に引用符は付けません。戻り値はフラグであり、個数や ID ではありません。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. RegisterCharacterGetterAliases

クライアントが現在把握している mobile の麻痺フラグを読み取ります。 Paralyzed は麻痺フラグを確認します。Is/Get の各別名、GetParalisa、Frozen、GetLocked も同じフラグを読み取ります。 ローカルデータの照会です。麻痺を与えたり治したりせず、終了を待つことも、サーバーに更新を要求することもありません。 この判定では value = TRUE、value = 1、IF value は同じ意味です。TRUE/FALSE に引用符は付けません。戻り値はフラグであり、個数や ID ではありません。

```csharp
void AddInteger(Func<int> getter, params string[] names)
            {
                foreach (string shortName in names)
                {
                    string name = "UO." + shortName;
                    if (!metadata.NativeSubrutineExists(name, 0))
                        metadata.Add(new NativeSubrutineDefinition(name, getter));
                    if (!metadata.IntrinsicVariableExists(name))
                        metadata.AddIntrinsicVariable(new NativeSubrutineDefinition(name, getter));
                }
            }

void AddState(Func<int, int> getter, params string[] names)
            {
                AddInteger(() => getter(bridge.Self), names);
                foreach (string shortName in names)
                {
                    string name = "UO." + shortName;
                    if (!metadata.NativeSubrutineExists(name, 1))
                        metadata.Add(new NativeSubrutineDefinition(name,
                            (Func<InjectionValue, int>)(value => getter(GetObject(value)))));
                }
            }

AddState(serial => bridge.GetLocked(serial),
                "Paralyzed", "IsParalyzed", "GetParalyzed",
                "IsParalysed", "GetParalysed", "GetParalisa",
                "Frozen", "IsFrozen", "GetFrozen");
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `RegisterCharacterGetterAliases`.

#### 2. GetLocked

`GetLocked` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。この段階で、`Get` が呼び出されます。

```csharp
public int GetLocked(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsParalyzed == true ? 1 : 0);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetLocked`.

外部コマンドの結果: Integer Boolean: 1 = TRUE - ロードされた mobile には IsParalyzed フラグがあります。 0 = FALSE - フ​​ラグなし、mobile が不明、削除されているか、オブジェクトがアイテムです。これは麻痺の時間ではなく、0 の結果で移動できることを保証するものではありません。


## 使用例

### TRUE で自分を確認する

```vb
# TRUE で自分を確認する
#
# クライアントが現在把握している mobile の麻痺フラグを読み取ります。
#
# Integer Boolean：読み込み済みの mobile に IsParalyzed がある場合は 1 = TRUE。フラグがない、mobile
# が不明または削除済み、あるいはアイテムの場合は 0 = FALSE。残り時間ではなく、0 でも移動できるとは限りません。

SUB Main()
    # 空の括弧は self を選びます。state は一回分のフラグを保存し、TRUE は数値定数 1 です。
    # FALSE でも、壁、スタミナ不足など別の移動阻害要因はあり得ます。

    VAR state = UO.GetParalyzed()
    IF state = TRUE THEN
        UO.Print('Paralysis flag is set')
    ELSE
        UO.Print('Paralysis flag is absent or unavailable')
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 空の括弧は self を選びます。state は一回分のフラグを保存し、TRUE は数値定数 1 です。
- FALSE でも、壁、スタミナ不足など別の移動阻害要因はあり得ます。

### 選択した mobile を確認する

```vb
# 選択した mobile を確認する
#
# クライアントが現在把握している mobile の麻痺フラグを読み取ります。
#
# Integer Boolean：読み込み済みの mobile に IsParalyzed がある場合は 1 = TRUE。フラグがない、mobile
# が不明または削除済み、あるいはアイテムの場合は 0 = FALSE。残り時間ではなく、0 でも移動できるとは限りません。

SUB Main()
    # target は最後のターゲットの serial を16進文字列で保存します。IsNpc はプレイヤーを含む読み込み済みの mobile を確認します。
    # 引数は保存済みの target を指定します。カーソルを開かず、lasttarget も変更しません。

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR state = UO.GetParalyzed(target)
        UO.Print('Selected mobile paralysis 1/0: ' + STR(state))
    ELSE
        UO.Print('No loaded mobile selected')
    END IF
END SUB
```

**パラメーターと実行の説明:**

- target は最後のターゲットの serial を16進文字列で保存します。IsNpc はプレイヤーを含む読み込み済みの mobile を確認します。
- 引数は保存済みの target を指定します。カーソルを開かず、lasttarget も変更しません。

### 上限を設けて麻痺解除を待つ

```vb
# 上限を設けて麻痺解除を待つ
#
# クライアントが現在把握している mobile の麻痺フラグを読み取ります。
#
# Integer Boolean：読み込み済みの mobile に IsParalyzed がある場合は 1 = TRUE。フラグがない、mobile
# が不明または削除済み、あるいはアイテムの場合は 0 = FALSE。残り時間ではなく、0 でも移動できるとは限りません。

SUB Main()
    # 100 ミリ秒の待機を最大10回行います。引数なしの呼び出しごとに self を読み直します。
    # ループ後には self の存在を別に確認します。約1秒と実行時間の観察であり、回復を保証するものではありません。

    VAR attempts = 0
    WHILE UO.GetParalyzed() = TRUE AND attempts < 10
        WAIT(100)
        attempts = attempts + 1
    WEND
    IF UO.IsNpc('self') THEN
        IF UO.GetParalyzed() = FALSE THEN
            UO.Print('Paralysis flag is clear')
        ELSE
            UO.Print('Still paralyzed')
        END IF
    ELSE
        UO.Print('Self is unavailable')
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 100 ミリ秒の待機を最大10回行います。引数なしの呼び出しごとに self を読み直します。
- ループ後には self の存在を別に確認します。約1秒と実行時間の観察であり、回復を保証するものではありません。

---

[ru](API-UO-GetParalyzed) · [en](API-UO-GetParalyzed-en) · [uk](API-UO-GetParalyzed-uk) · [de](API-UO-GetParalyzed-de) · [fr](API-UO-GetParalyzed-fr) · [it](API-UO-GetParalyzed-it) · [es](API-UO-GetParalyzed-es) · [zh-tw](API-UO-GetParalyzed-zh-tw) · [ja](API-UO-GetParalyzed-ja) · [ko](API-UO-GetParalyzed-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
