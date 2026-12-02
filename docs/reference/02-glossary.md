# 用語集

[README](../../README.md)　›　調べるとき　›　2. 用語集

> **このページでできること**
> マニュアルに出てくる言葉の意味を調べます。

| 用語 | 意味 | くわしく |
|---|---|---|
| サンプリング | 音を録音すること。録った音もサンプルと呼ぶ | [Mirageのしくみ](../basics/01-how-it-works.md) |
| Unityキー | 録った音が元の高さ・長さで鳴る鍵盤。標準ではLowerが左のE（17番目）、Upperが右のA（46番目） | [Mirageのしくみ](../basics/01-how-it-works.md) |
| Lower／Upper | 鍵盤の左側／右側のエリア。それぞれ専用の記憶（メモリ）を持つ | [Mirageのしくみ](../basics/01-how-it-works.md) |
| Top Key | [72]。そのWavesampleが受け持つ一番上の鍵盤 | [Mirageのしくみ](../basics/01-how-it-works.md) |
| スプリット | LowerとUpperの境目。標準は左から31番目と32番目の間 | [61鍵で弾く](../basics/07-play-61-keys.md) |
| Program（プログラム） | 鳴らし方の設定（エンベロープ、フィルターなど）。各側に4つ | [Mirageのしくみ](../basics/01-how-it-works.md)、[音色を編集する](../basics/04-edit-sounds.md) |
| Sound（サウンド） | WavesampleとProgramをひとまとめにした音色。ディスク1枚にLower・Upperそれぞれ3つ入る | [保存とプリセット管理](../basics/05-save-and-presets.md) |
| Wavesample（ウェーブサンプル） | 録音された波形と、その音程・音量・Top Keyなどの設定。各側に最大8つ | [マルチサンプリング](../deep/04-multisampling.md) |
| パラメーター | 番号で呼び出す設定項目。[73] のように書く | [パラメーター一覧](01-parameters.md) |
| ページ | メモリの位置の単位。各側256ページ（00〜FF）。[73]=34 で1ページ約0.009秒 | [ループ](../deep/02-loops.md) |
| 16進数 | 0〜9とA〜Fで数える表示（Aが10、Fが15）。FFが一番大きい | [ワークシート](03-worksheets.md#pages) |
| サンプリング周波数 | 1秒間に音を記録する回数。高いほど高音まで録れるが、短くしか録れない | [音質と音程のしくみ](../deep/01-sample-rate-and-pitch.md) |
| サンプルタイム | [73] の値。値が小さいほどサンプリング周波数が高い | [音質と音程のしくみ](../deep/01-sample-rate-and-pitch.md) |
| エイリアシング | 高すぎる音が録音時にザラザラした雑音に化ける現象 | [音質と音程のしくみ](../deep/01-sample-rate-and-pitch.md) |
| 入力フィルター | 録音前に高すぎる音を削るフィルター。[74] | [音質と音程のしくみ](../deep/01-sample-rate-and-pitch.md) |
| ループ | 音の一部をくり返して、押している間ずっと鳴らす機能 | [ループ](../deep/02-loops.md) |
| コーラス | 2つのオシレーターの音程を少しずらして、音を厚くする効果 | [音作りのアイデア](../deep/03-sound-design.md#chorus) |
| マルチサンプリング | 複数の音を録って鍵盤に並べること | [マルチサンプリング](../deep/04-multisampling.md) |
| OS | Mirageを動かすProgram。起動時にディスクから読み込む | [MASOS](../deep/06-masos.md#what) |
| 標準OS（Mirage OS） | ふつうのOS。演奏用。シーケンサーが使える | [MASOS](../deep/06-masos.md#what) |
| MASOS | 音作り用のOS。波形の編集ができる。シーケンサーは使えない | [MASOS](../deep/06-masos.md) |
| GoTek | フロッピーの代わりにUSBメモリを使う装置 | [GoTekとディスク](../basics/02-gotek-and-disks.md) |
| .hfe ファイル | GoTek用のディスクのファイル。1つがフロッピー1枚に当たる | [GoTekとディスク](../basics/02-gotek-and-disks.md) |
| MirageBlankDisk.hfe | USBメモリの「User Library」にある空ディスク。録音前の読み込みに使う | [はじめての録音](../basics/06-first-recording.md) |

---

[← 前：パラメーター一覧](01-parameters.md)　｜　[README](../../README.md)　｜　[次：ワークシート →](03-worksheets.md)
