# SimplePhaser

AUv3 Stereo Phaser Effect Plugin for macOS and iOS

---

## Overview

SimplePhaser is a four-stage stereo phaser that sweeps notches through your sound with an LFO and feeds the result back into itself.  
Set how fast it sweeps, how wide, where it sweeps around, how much it resonates, how the left and right channels move against each other, and how much of the effect you hear.  
It can follow the tempo of your host, and it comes with nine presets from a classic sweep to a fast throb.

---

## Parameters

| Parameter | Range | Default | Description |
|-----------|-------|---------|-------------|
| Rate | 0.05 – 10 Hz | 0.50 Hz | Speed of the sweep in cycles per second. When SYNC is on, this knob becomes Note. |
| Depth | 0 – 100 % | 80 % | Width of the sweep, up to 4 octaves. At 0 % the notches stay fixed and you hear a static phase-shifted tone. |
| Manual | 100 – 4000 Hz | 600 Hz | The center frequency the sweep moves around, in Hz. Lower values give a deeper, more hollow sound; higher values give a thinner, brighter one. |
| Feedback | -90 – +90 % | +60 % | How much of the output is fed back. Higher values make the resonance stronger. Negative values invert the phase and give a more vocal, nasal tone. |
| Stereo | 0 / 90 / 180 | 90 | Phase of the right channel's sweep relative to the left, in degrees. At 0 both channels move together; at 180 they are half a cycle apart. |
| Mix | 0 – 100 % | 50 % | Balance between the original sound and the phased sound. The two are crossfaded, so the output does not get louder than the input when Feedback is 0. |
| SYNC | Off / On | Off | Sets the sweep speed from the host tempo instead of Rate. |
| Note | 8 Bars – 1/16T | 1 Bar | Length of one sweep cycle when SYNC is on. 19 values from 8 bars to a sixteenth-note triplet. |

---

## Presets

Choose a preset from the host's preset list or with the < > buttons at the top left of the plugin.

| Preset | Rate | Depth | Manual | Feedback | Stereo | Mix |
|--------|------|-------|--------|----------|--------|-----|
| Default | 0.50 Hz | 80 % | 600 Hz | +60 % | 90 | 50 % |
| Fast Throb | 5.00 Hz | 50 % | 800 Hz | +30 % | 0 | 50 % |
| Slow Swirl | 0.08 Hz | 100 % | 500 Hz | +60 % | 180 | 50 % |
| Stone Color | 0.30 Hz | 70 % | 500 Hz | +80 % | 90 | 50 % |
| Block Sweep | 0.80 Hz | 100 % | 400 Hz | +70 % | 90 | 50 % |
| Script Sweep | 0.40 Hz | 90 % | 600 Hz | +25 % | 90 | 50 % |
| Resonant Vowel | 0.15 Hz | 20 % | 700 Hz | -85 % | 90 | 100 % |
| Wide Stereo | 0.30 Hz | 85 % | 800 Hz | +55 % | 180 | 50 % |
| Static Notch | 0.50 Hz | 0 % | 380 Hz | +50 % | 0 | 50 % |

- A preset sets Rate, Depth, Manual, Feedback, Stereo and Mix. SYNC and Note are left as you set them.
- While SYNC is on, the Rate value of a preset is not used, because the sweep speed comes from Note.
- After choosing a preset, you can keep turning the knobs. The preset name stays as the starting point.

---

## Signal Flow

```
                 ┌────────── Feedback ←── Lowpass ←──┐
                 ↓                                    │
Input ──→ (+) ──→ All-pass ×4 (swept by LFO) ─────────┴──→ Mix ──→ Output
                       ↑                                      ↑
          LFO (Rate or Note, Depth, Stereo)                   │
          around Manual                                       │
Input ─────────────────────── Dry ────────────────────────────┘
```

Four all-pass stages in a row turn the phase of the sound, and mixing it with the original makes two notches. The LFO moves the notch frequencies on a logarithmic scale, so the sweep sounds even across the range.  
The sweep moves around Manual by half of Depth in each direction, so changing Depth does not shift the center.  
The notch frequencies are calculated from the sample rate, so the sound stays the same across sample rates.  
The left and right channels use the same LFO with the phase offset set by Stereo.  
A mono input is sent to both channels, so Stereo can spread it across the stereo field on a track with stereo output.

---

## Tempo Sync

- With SYNC on, the sweep follows the host tempo and the song position. Moving the playhead does not shift the sweep against the bars.
- When the playhead jumps, the sweep glides to its new position over a short time to avoid clicks.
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

SimplePhaserは、LFOでノッチ(音が打ち消し合う谷)を動かし、その音を自分自身に戻す4段のステレオフェイザーです。  
動く速さ、幅、動きの中心、共鳴の強さ、左右の動きの関係、エフェクトの量を設定して使います。  
ホストのテンポに同期でき、定番のスイープから速い揺れまで、9つのプリセットを用意しています。

---

## パラメータ

| パラメータ | 範囲 | 初期値 | 説明 |
|----------|------|--------|------|
| Rate | 0.05 – 10 Hz | 0.50 Hz | 1秒あたりの往復回数。SYNCがOnのときは、このノブがNoteに切り替わる |
| Depth | 0 – 100 % | 80 % | スイープの幅(最大4オクターブ)。0 %ではノッチが固定され、動かない位相変化の音になる |
| Manual | 100 – 4000 Hz | 600 Hz | スイープが動く中心の周波数(Hz)。小さいと深く中空な音、大きいと薄く明るい音になる |
| Feedback | -90 – +90 % | +60 % | 出力を戻す量。大きいほど共鳴が強くなる。マイナスにすると位相が反転し、母音のような鼻にかかった音になる |
| Stereo | 0 / 90 / 180 | 90 | 左に対する右チャンネルの動きの位相(度)。0では左右が一緒に動き、180では半周期ずれて動く |
| Mix | 0 – 100 % | 50 % | 原音とフェイザー音のバランス。2つをクロスフェードするため、Feedbackが0のとき、出力は入力より大きくならない |
| SYNC | Off / On | Off | Rateの代わりに、ホストのテンポで動く速さを決める |
| Note | 8 Bars – 1/16T | 1 Bar | SYNCがOnのときの、1周期の長さ。8小節から16分3連符までの19段階 |

---

## プリセット

ホストのプリセット一覧、またはプラグイン左上の < > ボタンで選びます。

| プリセット | Rate | Depth | Manual | Feedback | Stereo | Mix |
|-----------|------|-------|--------|----------|--------|-----|
| Default | 0.50 Hz | 80 % | 600 Hz | +60 % | 90 | 50 % |
| Fast Throb | 5.00 Hz | 50 % | 800 Hz | +30 % | 0 | 50 % |
| Slow Swirl | 0.08 Hz | 100 % | 500 Hz | +60 % | 180 | 50 % |
| Stone Color | 0.30 Hz | 70 % | 500 Hz | +80 % | 90 | 50 % |
| Block Sweep | 0.80 Hz | 100 % | 400 Hz | +70 % | 90 | 50 % |
| Script Sweep | 0.40 Hz | 90 % | 600 Hz | +25 % | 90 | 50 % |
| Resonant Vowel | 0.15 Hz | 20 % | 700 Hz | -85 % | 90 | 100 % |
| Wide Stereo | 0.30 Hz | 85 % | 800 Hz | +55 % | 180 | 50 % |
| Static Notch | 0.50 Hz | 0 % | 380 Hz | +50 % | 0 | 50 % |

- プリセットはRate、Depth、Manual、Feedback、Stereo、Mixを設定します。SYNCとNoteは、設定したままになります。
- SYNCがOnの間は、動く速さをNoteで決めるため、プリセットのRateの値は使われません。
- プリセットを選んだ後もノブを動かせます。プリセット名は、元にした音として表示されたままになります。

---

## 信号フロー

```
                 ┌────────── Feedback ←── ローパス ←──┐
                 ↓                                     │
入力 ──→ (+) ──→ オールパス ×4(LFOで動く) ────────────┴──→ Mix ──→ 出力
                      ↑                                       ↑
         LFO(Rate または Note、Depth、Stereo)                 │
         Manualを中心に動く                                   │
入力 ─────────────────────── 原音 ────────────────────────────┘
```

4段のオールパスで音の位相を回し、原音と混ぜると2つのノッチができます。LFOはノッチの周波数を対数軸で動かすため、全域で均等なスイープに聴こえます。  
動きはManualを中心に、Depthの半分ずつ両側へ動きます。そのため、Depthを変えても中心はずれません。  
ノッチの周波数はサンプルレートから計算するため、サンプルレートの違いによらず同じ音です。  
左右のチャンネルは同じLFOを使い、Stereoで決めた位相差を付けます。  
モノラル入力は左右両方に送るため、ステレオ出力のトラックではStereoで左右に広げられます。

---

## テンポ同期

- SYNCがOnのとき、動きはホストのテンポと曲の位置に合わせます。再生位置を移動しても、小節に対する動きの位置はずれません。
- 再生位置が飛んだときは、クリックを防ぐため、短い時間をかけて新しい位置へ移します。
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
