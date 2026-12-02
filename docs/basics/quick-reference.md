# 早見表

[README](../../README.md)　›　ルート2：サンプリング　›　早見表（印刷用）

詳しい手順 → [はじめての録音](06-first-recording.md)

## 録音の流れ（Lower）
1. GoTekで「User Library」の **MirageBlankDisk.hfe** を選ぶ → **LOAD LOWER + LOAD UPPER → 1 → ENTER**
2. **0/PROG** で「L」を確認
3. 設定：[26]=1　[73]=34　[74]=90　[75]=on　[76]=10　[77]=oF
4. **SAMPLE LOWER** → 音源の音量で合わせる（一番上のバーが「たまに」点く）
5. **ENTER** → 音を出す → **SF**
6. 左側の **E**（左から17番目）がUnityキー
7. 音程：[67]＝オクターブ、[68]＝細かく（変えたら弾き直す）
8. 61鍵で鳴らす：[26]=1 → [72]=61（録り直したらやり直し）
9. 保存：自分用プリセットを挿入 → `PARAM → 11`（左右なら `13`）→ `1〜3` → `ENTER`

## 読み込み・保存
- 読み込み：GoTekで挿入 → `LOAD LOWER / Upper → 1〜3 → ENTER`
- Program切り替え：`0/PROG → 1〜4`
- ライブラリを61鍵で：`PARAM → 26 → 1` → `PARAM → 72 → 61`
- 保存：自分用プリセットを挿入 → `PARAM → 11 / 12 / 13 → 1〜3 → ENTER`

## よく使うパラメーター
| 番号 | 内容 | いつもの値 |
|---|---|---|
| [11]/[12]/[13] | Save Lower / Upper / Both | — |
| [26] | Wavesample Select | 1 |
| [67]・[68] | Relative Tuning Coarse / Fine | — |
| [69] | Relative Amplitude | 63（最大） |
| [72] | Top Key | Lower 31／Upper 61（全鍵なら Lower を 61） |
| [73] | Sample Time Adjust | 34 |
| [74] | Input Filter Freq | 90 |
| [75] | Line Level Input | on |
| [76] | Sampling Threshold | 10 |
| [77] | User Multisampling | oF |

## 困ったら
| 症状 | まず確認 |
|---|---|
| 鳴らない | 0/PROG でL/U。反対側に録っていないか |
| 頭が切れる | [76] を下げる |
| 頭に無音 | [76] を上げる |
| 割れる | 音源の音量を下げる |
| ザラザラ | [74] を下げる |
| すぐ消える・こもる | 空ディスクを読み込んでから録ったか |
| nS | 音が来ていない（接続・音量・[75]） |
| 止まった | 電源を入れ直す（GoTekのランプ点灯中は触らない） |

**GoTekのランプ点灯中は触らない。電源を切る前に保存する。**

---

[README](../../README.md)　｜　[詳しい手順：はじめての録音](06-first-recording.md)
