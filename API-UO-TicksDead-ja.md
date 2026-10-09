# UO.TicksDead

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

初めて気づいた死亡を読み取るか、マークを付けます。

## 正確な構文

```text
UO.TicksDead() -> Integer
```

## パラメーター

引数はありません。

## 戻り値

Integer - runtime の開始から 10 分の 1 秒以内の UO.Timer (元は 0)。死亡者数や死亡期間ではありません。

## 動作

- 通話のたびに、 bridge.Dead()!=0 そして ticksDead==0、保存します Timer()。それ以外の場合は同じものを返します ticksDead。復活後、この方法ではフィールドはリセットされません。
- これは、観察された死亡時の最初の TicksDead 呼び出しのタイムスタンプであり、サーバー イベントの正確な時刻ではありません。最初の 10 分の 1 秒で、0 の値をリセットできます。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. TicksDead

初めて気づいた死亡を読み取るか、マークを付けます。

通話のたびに、 bridge.Dead()!=0 そして ticksDead==0、保存します Timer()。それ以外の場合は同じものを返します ticksDead。復活後、この方法ではフィールドはリセットされません。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `TicksDead`.

#### 2. Timer

通話のたびに、 bridge.Dead()!=0 そして ticksDead==0、保存します Timer()。それ以外の場合は同じものを返します ticksDead。復活後、この方法ではフィールドはリセットされません。

Integer - runtime の開始から 10 分の 1 秒以内の UO.Timer (元は 0)。死亡者数や死亡期間ではありません。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `Timer`.

これは、観察された死亡時の最初の TicksDead 呼び出しのタイムスタンプであり、サーバー イベントの正確な時刻ではありません。最初の 10 分の 1 秒で、0 の値をリセットできます。


## 使用例

### 直接電話

```vb
# 直接電話
#
# 初めて気づいた死亡を読み取るか、マークを付けます。
#
# Integer - runtime の開始から 10 分の 1 秒以内の UO.Timer (元は 0)。死者数ではなく、
# 死亡期間。

Sub Main()
    # 初めて気づいた死亡を読み取るか、マークを付けます。

    # 初めて気づいた死亡を読み取るか、マークを付けます。
    UO.Print(UO.TicksDead())
End Sub
```

**パラメーターと実行の説明:**

- 初めて気づいた死亡を読み取るか、マークを付けます。

### 明示的なオプション

```vb
# 明示的なオプション
#
# 初めて気づいた死亡を読み取るか、マークを付けます。
#
# Integer - runtime の開始から 10 分の 1 秒以内の UO.Timer (元は 0)。死者数ではなく、
# 死亡期間。

Sub Main()
    # 通話のたびに、 bridge.Dead()!=0 そして ticksDead==0、保存します Timer()。それ以外の場合は戻ります
    # 元ticksDead。復活後、この方法ではフィールドはリセットされません。

    # 通話のたびに、 bridge.Dead()!=0 そして ticksDead==0、保存します Timer()。それ以外の場合は同じものを返します ticksDead。復活後、この方法ではフィールドはリセットされません。
    If UO.IsDead() Then
        Dim stamp = UO.TicksDead()
        UO.Print(UO.Timer() - stamp)
    End If
End Sub
```

**パラメーターと実行の説明:**

- 通話のたびに、 bridge.Dead()!=0 そして ticksDead==0、保存します Timer()。それ以外の場合は同じものを返します ticksDead。復活後、この方法ではフィールドはリセットされません。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# 初めて気づいた死亡を読み取るか、マークを付けます。
#
# Integer - runtime の開始から 10 分の 1 秒以内の UO.Timer (元は 0)。死者数ではなく、
# 死亡期間。

Sub Main()
    # これは、観察された死亡時の TicksDead の最初の呼び出しのマークであり、サーバーの正確な時刻ではありません
    # イベント。最初の 10 分の 1 秒で、0 の値をリセットできます。

    # これは、観察された死亡時の最初の TicksDead 呼び出しのタイムスタンプであり、サーバー イベントの正確な時刻ではありません。最初の 10 分の 1 秒で、0 の値をリセットできます。
    Dim before = UO.TicksDead()
    UO.Wait(500)
    UO.Print(before = UO.TicksDead())
End Sub
```

**パラメーターと実行の説明:**

- これは、観察された死亡時の最初の TicksDead 呼び出しのタイムスタンプであり、サーバー イベントの正確な時刻ではありません。最初の 10 分の 1 秒で、0 の値をリセットできます。

---

[ru](API-UO-TicksDead) · [en](API-UO-TicksDead-en) · [uk](API-UO-TicksDead-uk) · [de](API-UO-TicksDead-de) · [fr](API-UO-TicksDead-fr) · [it](API-UO-TicksDead-it) · [es](API-UO-TicksDead-es) · [zh-tw](API-UO-TicksDead-zh-tw) · [ja](API-UO-TicksDead-ja) · [ko](API-UO-TicksDead-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
