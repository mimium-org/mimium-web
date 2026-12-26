---
title: オーディオプラグイン
bookCollapseSection: false
date: 2026-12-26
weight: 15
description: DAWの中でmimiumを使ってシンセやエフェクトを作る
draft: false
---

# Mimium Audio Plugin

**Mimium Audio Plugin** は、DAWの中でmimiumのコードを書いて、自分だけのシンセやエフェクトを作れるプラグインです。プラグインの画面でコードを編集すると、音を途切れさせずに変更を反映できます。

{{< plugin-download >}}

<img src="https://raw.githubusercontent.com/mimium-org/mimium-audio-plugin/main/docs/images/instrument.png" alt="シンセのコードと8つのノブが表示されたプラグインの画面" width="2360" height="1520" style="height:auto" />

インストーラーには2つのプラグインが含まれています。どちらもVST3、CLAP、Audio Unit（macOSのみ）に対応しています。

| プラグイン | 使う場所 | 最初の動作 |
|---|---|---|
| **Mimium Audio Plugin** | インストゥルメントトラック | MIDIノートでシンプルなシンセを鳴らす |
| **Mimium Audio Plugin FX** | オーディオトラック（インサートエフェクト） | 音をそのまま通し、ノブで音量を調整する |

## 特徴

- **DAWの中でライブコーディング**：コードを変更しても、オシレーターの位相やエコーの残響が引き継がれます。
- **MIDI入力**：`midi_note_mono!` でDAWのノートを演奏できます。
- **ノブとオートメーション**：`Control!` でコード中の値を8つのノブのいずれかに割り当て、DAWからオートメーションできます。
- **AIで編集**：プログラムをファイルとして共有し、動作中のプログラムをAIエージェントや他のエディタから編集できます。
- **ライブラリ同梱**：[mimiumのライブラリ](../user_guide/library)はプラグインに付属しています。

## インストール

| | 動作環境 | インストーラー | アンインストール方法 |
|---|---|---|---|
| **macOS** | macOS 13以降（Appleシリコン） | `.pkg` | 同じリリースにある `Uninstall` パッケージを実行 |
| **Windows** | 64ビット版Windows | `.msi` | 設定 > アプリ |

上のボタンからインストーラーをダウンロードして実行し、DAWでプラグインを再スキャンしてください。すべてのバージョンは[リリースページ](https://github.com/mimium-org/mimium-audio-plugin/releases)にあります。

> [!WARNING] Intel Macには対応していません
> macOSではAppleシリコンを搭載したMacでのみ動作します。

## はじめかた

1. **Mimium Audio Plugin** をインストゥルメントトラックに挿し、画面を開きます。
2. ノートを演奏すると、エディタに表示されているコードのシンセが鳴ります。
3. **☰** をクリックして、別のサンプルを選びます。自動で鳴るサンプルは、DAWを再生すると音が出ます。
4. コードを変更します。DAWの停止中は、入力を止めると自動でコンパイルされます。再生中は **⌘Enter**（Windowsでは **Ctrl+Enter**）を押すと変更が反映されます。
5. 画面下部のノブを回すか、DAWからオートメーションします。

コードに誤りがあると右上にメッセージが表示され、最後に動作したプログラムが鳴り続けます。コードとノブの値はDAWのプロジェクトに保存されます。

## シンセを書く

`dsp` は左右の出力を返します。`midi_note_mono!` で演奏中のノートを取得できます。

```rust
use osc::saw
use env::adsr
use filter::lowpass
use core::midi_to_hz

fn dsp() {
  let cutoff = Control!("Cutoff", 2000.0)
  let release = Control!("Release", 0.3)
  let gain = Control!("Gain", 0.3)

  let note = midi_note_mono!(0.0, 69.0, 0.0)
  let gate = if (note.velocity > 0.0) 1.0 else 0.0
  let amp = adsr(0.01, 0.2, 0.7, release, gate) * gain

  let out = lowpass(saw(midi_to_hz(note.pitch), 0.0), cutoff, 1.0) * amp
  (out, out)
}
```

## エフェクトを書く

**Mimium Audio Plugin FX** では、`dsp` が左右の入力も受け取ります。

```rust
fn dsp(input:(float,float)) {
  let gain = Control!("Gain", 0.5)
  let (left, right) = input
  (left * gain, right * gain)
}
```

## もっと詳しく

- [マニュアルとソースコード](https://github.com/mimium-org/mimium-audio-plugin)（英語）：ノブの範囲やAIでの編集などの詳細
- [更新履歴](https://github.com/mimium-org/mimium-audio-plugin/blob/main/CHANGELOG.md)（英語）
- [問題を報告する](https://github.com/mimium-org/mimium-audio-plugin/issues)
- [mimiumの文法](../user_guide/syntax-semantics)
