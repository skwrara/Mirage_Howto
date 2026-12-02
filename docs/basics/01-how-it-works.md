# Mirageのしくみ

[README](../../README.md)　›　ルート1：基本　›　1. Mirageのしくみ

> **このページでできること**
> Mirageの音色とディスクの構造、Lower/Upperの関係、パネル操作の型。以降のページはすべて、この組み合わせの応用です。

---

## 1. 音色とディスクの階層構造

```
ディスク1枚（GoTek上の .hfe ファイル1つ）
├─ Sound #1 ─ Lower Sound #1 ＋ Upper Sound #1
├─ Sound #2 ─ Lower Sound #2 ＋ Upper Sound #2
├─ Sound #3 ─ Lower Sound #3 ＋ Upper Sound #3
└─ Sequence #1〜#8（シーケンサーのデータ。このマニュアルでは扱わない）
```

1つのSound（LowerまたはUpperの片方）の中身：

```
Lower Sound（またはUpper Sound）
├─ Wavesample（波形データ）× 最大8 … それぞれ Top Key [72] で受け持つ鍵盤の範囲を持つ
└─ Program × 4 … 同じ波形に対する4通りの鳴らし方（フィルター、エンベロープ、Mix Mode など）
```

- **Wavesample**：録音された波形と、その鳴らし方の基本設定（音程、音量、受け持つ鍵盤など）
- **Program**：鳴らし方の設定。Wavesampleは共通のまま、Programを切り替えるだけで音色が変わる
- サンプリングで差し替わるのは Wavesample だけ。**Program は直前に読み込んだ音色のものが残る**（→ [はじめての録音](06-first-recording.md) で空ディスクを読み込む理由）

## 2. LowerとUpperは独立した2台

鍵盤は左右に分かれ、**LowerとUpperはパラメーターを一切共有しない、独立した2つの音色**として動きます。メモリもそれぞれ64KB（標準設定で約2.2秒分）を持ちます。

```
 鍵盤番号  1 ............................ 31 | 32 ......................... 61
          C                            F# | G                            C
          ←────────── Lower ────────────→ | ←────────── Upper ──────────→
                       ↑                                   ↑
               Unityキー：E（17番目）               Unityキー：A（46番目）
```

**Unityキー**：録音したときと同じ速さで再生される鍵盤。ここで弾くと元の高さ・長さで鳴ります。そこから離れるほど、上では高く短く、下では低く長く（こもって）なります。自然に聞こえるのは上下1オクターブ程度まで。

**Top Keyの判定順**：鍵盤は「Lower Wavesample 1→8、Upper Wavesample 1→8」の順に、各Wavesampleが左端から自分の [72] Top Key までの空いている鍵盤を取っていきます。Lowerが先に取るので、LowerのTop Keyを61にすると全鍵盤がLowerになります。

<a id="check-side"></a>

### 編集の前に、必ず 0/PROG で対象を確認

`0/PROG` → 表示 `L1`〜`L4` なら Lower、`U1`〜`U4` なら Upper（数字はProgram番号）。もう一度押すと反対側に切り替わり、`CANCEL` で確定します。

確認せずに編集すると、「設定したのに音が変わらない（実は反対側を編集していた）」という事故になります。

## 3. 操作の型

| 操作 | 内容 |
|---|---|
| `PARAM → 番号2桁 → VALUE → ▲/▼` | パラメーターを選んで値を変える。すべての設定はこの型 |
| `0/PROG` | 操作対象（L/U）の確認・切り替え。`0/PROG → 1〜4` でProgramの切り替え |
| `LOAD UPPER / Lower → 1〜3 → ENTER` | ディスクから音色を読み込む（→ [音色を読み込む](03-load-sounds.md)） |
| `PARAM → 11 / 12 / 13 → 1〜3 → ENTER` | Lower / Upper / 両方を保存（→ [保存とプリセット管理](05-save-and-presets.md)） |
| `SAMPLE LOWER / Upper → ENTER` | サンプリング（→ [はじめての録音](06-first-recording.md)） |
| `ENTER` / `CANCEL` | 実行 / 取り消し。ENTER前ならCANCELで安全に中止できる |

- パラメーター番号の1桁目を押した時点で `L` か `U` が点滅し、操作対象がわかる
- 値を変えたら、**鍵盤を弾き直さないと変化は聞こえない**
- 一部の値は16進数（00〜FF）で表示される
- 番号の意味 → [パラメーター一覧](../reference/01-parameters.md)

## よくある事故

| 事故 | 原因と対策 |
|---|---|
| 設定したのに音が変わらない | 反対側（L/U）を編集していた。編集前に `0/PROG` |
| 録った音がすぐ消える・こもる・揺れる | 前の音色のProgramが残っていた。録る前に MirageBlankDisk.hfe を読み込む |
| 電源を切ったら音色が消えた | メモリは電源を切ると消える。必ず保存（→ [保存とプリセット管理](05-save-and-presets.md)） |

---

[README](../../README.md)　｜　[次：GoTekとディスク →](02-gotek-and-disks.md)
