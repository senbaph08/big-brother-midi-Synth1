# Big Brother — Hybrid 85 Rev12（Synth1 伴奏版）

Synth1 を 85 台使った伴奏アレンジの REAPER プロジェクト、MIDI、音色プリセット、音色一覧です。
ガイドメロディは入っていません。

- 190 BPM、4/4、約 3 分 22.8 秒
- 44.1 kHz / 24 bit ステレオ想定（全曲 −14.30 LUFS、最大 −1.06 dBTP）

## 中身

| パス | 内容 |
| --- | --- |
| `project/Big Brother - Hybrid 85 Rev12.rpp` | REAPER プロジェクト（85 台の Synth1 の設定と演奏データ入り） |
| `midi/Big Brother - Hybrid 85 Rev12.mid` | SMF 形式 1、960 PPQ、86 トラック |
| `presets/sy1/001.sy1` 〜 `085.sy1` | Synth1 形式の音色 |
| `presets/fxp/` | 同じ 85 音色の VST2 プリセット（.fxp） |
| `presets/Brotherhood - Hybrid 85 Rev12.zip` | Synth1 の外部バンク（zipbank）用 |
| `音色一覧.csv` | 音色番号・役割・トラック・MIDI ポート/チャンネル・使う CC などの一覧 |

3 形式のプリセットはすべて同じ 85 音色です。

## 必要なもの

- [REAPER](https://www.reaper.fm/)（7.36 x64 で確認）
- [Synth1](https://daichilab.sakura.ne.jp/softsynth/) 64bit VST（`Synth1 VST64.dll`）

## 再生方法

`project/Big Brother - Hybrid 85 Rev12.rpp` を REAPER で開き、曲の先頭から再生します。
約 0.5 秒後に演奏が始まります。音色はプロジェクトに保存済みなので、プリセットの手動読み込みは不要です。

Synth1 が見つからない場合は、REAPER の「設定」→「プラグイン」→「VST」で Synth1 を置いたフォルダーを再スキャンしてください。

## 音色と MIDI を別のプロジェクトで使う場合

- MIDI はテンポ・マーカー用 1 本と音源用 85 本の計 86 トラックです。ポート番号は 0〜5、各ポートのチャンネルは 1〜16（最終ポートは 1〜5）です。
- チャンネル番号が同じトラックも個別に読み込み、各演奏トラックに Synth1 を 1 台ずつ置いてください。
- MIDI 単体には音色設定が含まれません。`音色一覧.csv` に従って 001〜085 を順に割り当てます。
- CC1・CC2・CC7・CC10・ピッチベンドはすべて残してください。
  - 音色 064、067、068、069、075 は CC1 を最後の発音のリリースに割り当てています。
  - 音色 032、036、037 は CC2 で定位、080、081 は CC2 で Synth1 内蔵 EQ の中心周波数を制御します。

Synth1 のノイズや揺れにより、再生ごとに音はわずかに変わります。
