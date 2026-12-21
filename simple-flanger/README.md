# SimpleFlanger

AUv3 Stereo Flanger Effect Plugin for macOS and iOS

---

## Overview

SimpleFlanger is a stereo flanger that sweeps a short delay with an LFO and feeds the delayed sound back into itself.  
Set how fast it sweeps, how wide, where it sweeps around, how much it resonates, how the left and right channels move against each other, and how much of the effect you hear.  
It can follow the tempo of your host, and it comes with nine presets from a classic sweep to a jet-like whoosh.

---

## Parameters

| Parameter | Range | Default | Description |
|-----------|-------|---------|-------------|
| Rate | 0.05 – 10 Hz | 0.50 Hz | Speed of the sweep in cycles per second. When SYNC is on, this knob becomes Note. |
| Depth | 0 – 100 % | 35 % | Width of the sweep. At 0 % the delay stays fixed and you hear a static comb filter. |
| Manual | 0.1 – 10 ms | 3.00 ms | The delay time the sweep moves around. Lower values give a higher, thinner sound; higher values give a lower, thicker one. |
| Feedback | -95 – +95 % | +60 % | How much of the delayed sound is fed back. Higher values make the resonance stronger. Negative values invert the phase and give a hollower, more metallic tone. |
| Stereo | 0 / 90 / 180 | 90 | Phase of the right channel's sweep relative to the left, in degrees. At 0 both channels move together; at 180 they are half a cycle apart. |
| Mix | 0 – 100 % | 50 % | Balance between the original sound and the flanged sound. At 50 % the two are equal and the notches are deepest. |
| SYNC | Off / On | Off | Sets the sweep speed from the host tempo instead of Rate. |
| Note | 8 Bars – 1/16T | 1 Bar | Length of one sweep cycle when SYNC is on. 19 values from 8 bars to a sixteenth-note triplet. |

---

## Presets

Choose a preset from the host's preset list or with the < > buttons at the top left of the plugin.

| Preset | Rate | Depth | Manual | Feedback | Stereo | Mix |
|--------|------|-------|--------|----------|--------|-----|
| Default | 0.50 Hz | 35 % | 3.0 ms | +60 % | 90 | 50 % |
| Classic Sweep | 0.50 Hz | 70 % | 3.0 ms | +50 % | 90 | 50 % |
| Jet Flyby | 0.25 Hz | 100 % | 5.0 ms | +85 % | 90 | 50 % |
| Subtle Chorus | 0.80 Hz | 25 % | 6.0 ms | +10 % | 90 | 35 % |
| Metallic Robot | 0.10 Hz | 10 % | 1.5 ms | -90 % | 0 | 50 % |
| Wide Stereo | 0.30 Hz | 60 % | 3.0 ms | +40 % | 180 | 50 % |
| Slow Ocean | 0.07 Hz | 100 % | 4.0 ms | +70 % | 180 | 50 % |
| Auto-Wah Fast | 5.00 Hz | 20 % | 2.0 ms | +60 % | 0 | 50 % |
| Static Comb | 0.50 Hz | 0 % | 2.0 ms | +80 % | 0 | 50 % |

- A preset sets Rate, Depth, Manual, Feedback, Stereo and Mix. SYNC and Note are left as you set them.
- While SYNC is on, the Rate value of a preset is not used, because the sweep speed comes from Note.
- After choosing a preset, you can keep turning the knobs. The preset name stays as the starting point.

---

## Signal Flow

```
                  ┌──────────── Feedback ←── Lowpass ←──┐
                  ↓                                        │
Input ──→ (+) ──→ Delay Line ──→ Interpolated Read ───────┴──→ Mix ──→ Output
                       ↑                                          ↑
            LFO (Rate or Note, Depth, Stereo)                     │
            around Manual                                         │
Input ──────────────────────────── Dry ───────────────────────────┘
```

The delay time moves around Manual by half of Depth in each direction, so changing Depth does not shift the center of the sweep.  
The left and right channels use the same LFO with the phase offset set by Stereo.  
A mono input is sent to both channels, so Stereo can spread it across the stereo field on a track with stereo output.

---

## Tempo Sync

- With SYNC on, the sweep follows the host tempo and the song position. Moving the playhead does not shift the sweep against the bars.
- When the playhead jumps, the delay time glides to its new position over a short time to avoid clicks.
- While the host is stopped, the sweep keeps running so you can set up the sound.
- When the host does not provide a tempo, 120 BPM is used.

---

## Compatibility

- macOS 13.5 or later
- iOS 15.5 or later
- AUv3 compatible: Logic Pro, GarageBand

---

## Support

For support and inquiries, please contact us at:

**contact@knaka.net**

---

## 概要

SimpleFlangerは、短いディレイをLFOで動かし、ディレイ音を自分自身に戻して響きを作るステレオフランジャーです。  
動く速さ、幅、動きの中心、共鳴の強さ、左右の動きの関係、エフェクトの量を設定して使います。  
ホストのテンポに同期でき、定番のスイープからジェット機のような効果まで、9つのプリセットを用意しています。

---

## パラメータ

| パラメータ | 範囲 | 初期値 | 説明 |
|----------|------|--------|------|
| Rate | 0.05 – 10 Hz | 0.50 Hz | 1秒あたりの往復回数。SYNCがOnのときは、このノブがNoteに切り替わる |
| Depth | 0 – 100 % | 35 % | スイープの幅。0 %ではディレイが固定され、動かない櫛形フィルターの音になる |
| Manual | 0.1 – 10 ms | 3.00 ms | スイープが動く中心のディレイ時間。小さいと高く薄い音、大きいと低く厚い音になる |
| Feedback | -95 – +95 % | +60 % | ディレイ音を戻す量。大きいほど共鳴が強くなる。マイナスにすると位相が反転し、中空で金属的な音になる |
| Stereo | 0 / 90 / 180 | 90 | 左に対する右チャンネルの動きの位相(度)。0では左右が一緒に動き、180では半周期ずれて動く |
| Mix | 0 – 100 % | 50 % | 原音とフランジャー音のバランス。50 %で両者が等量になり、谷が最も深くなる |
| SYNC | Off / On | Off | Rateの代わりに、ホストのテンポで動く速さを決める |
| Note | 8 Bars – 1/16T | 1 Bar | SYNCがOnのときの、1周期の長さ。8小節から16分3連符までの19段階 |

---

## プリセット

ホストのプリセット一覧、またはプラグイン左上の < > ボタンで選びます。

| プリセット | Rate | Depth | Manual | Feedback | Stereo | Mix |
|-----------|------|-------|--------|----------|--------|-----|
| Default | 0.50 Hz | 35 % | 3.0 ms | +60 % | 90 | 50 % |
| Classic Sweep | 0.50 Hz | 70 % | 3.0 ms | +50 % | 90 | 50 % |
| Jet Flyby | 0.25 Hz | 100 % | 5.0 ms | +85 % | 90 | 50 % |
| Subtle Chorus | 0.80 Hz | 25 % | 6.0 ms | +10 % | 90 | 35 % |
| Metallic Robot | 0.10 Hz | 10 % | 1.5 ms | -90 % | 0 | 50 % |
| Wide Stereo | 0.30 Hz | 60 % | 3.0 ms | +40 % | 180 | 50 % |
| Slow Ocean | 0.07 Hz | 100 % | 4.0 ms | +70 % | 180 | 50 % |
| Auto-Wah Fast | 5.00 Hz | 20 % | 2.0 ms | +60 % | 0 | 50 % |
| Static Comb | 0.50 Hz | 0 % | 2.0 ms | +80 % | 0 | 50 % |

- プリセットはRate、Depth、Manual、Feedback、Stereo、Mixを設定します。SYNCとNoteは、設定したままになります。
- SYNCがOnの間は、動く速さをNoteで決めるため、プリセットのRateの値は使われません。
- プリセットを選んだ後もノブを動かせます。プリセット名は、元にした音として表示されたままになります。

---

## 信号フロー

```
                 ┌──────────── Feedback ←── ローパス ←───┐
                 ↓                                        │
入力 ──→ (+) ──→ ディレイライン ──→ 補間付き読み出し ─────┴──→ Mix ──→ 出力
                      ↑                                          ↑
         LFO（Rate または Note、Depth、Stereo）                  │
         Manualを中心に動く                                      │
入力 ─────────────────────────── 原音 ────────────────────────────┘
```

ディレイ時間はManualを中心に、Depthの半分ずつ両側へ動きます。そのため、Depthを変えても動きの中心はずれません。  
左右のチャンネルは同じLFOを使い、Stereoで決めた位相差を付けます。  
モノラル入力は左右両方に送るため、ステレオ出力のトラックではStereoで左右に広げられます。

---

## テンポ同期

- SYNCがOnのとき、動きはホストのテンポと曲の位置に合わせます。再生位置を移動しても、小節に対する動きの位置はずれません。
- 再生位置が飛んだときは、クリックを防ぐため、ディレイ時間を短い時間をかけて新しい位置へ移します。
- ホストが停止している間も動き続けるため、音を出しながら設定できます。
- ホストがテンポを提供しない場合は、120 BPMを使います。

---

## 動作環境

- macOS 13.5 以降
- iOS 15.5 以降
- AUv3対応：Logic Pro、GarageBand

---

## サポート

お問い合わせはこちらまでメールをお送りください：

**contact@knaka.net**
