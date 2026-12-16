# SimpleAutoWah

AUv3 Auto Wah Effect Plugin for macOS and iOS

---

## Overview

SimpleAutoWah is a stereo auto wah that sweeps a resonant filter with an LFO, with the depth of the sweep following the level of your playing.  
Set the range of the wah, how fast it moves, how the left and right channels move against each other, and how much of the effect you hear.  
The sweep opens up gradually as sound comes in and settles back as it fades.

---

## Parameters

| Parameter | Range | Default | Description |
|-----------|-------|---------|-------------|
| WahBottom | 0 – 100 | 24 | The lower end of the wah sweep. Higher values move it to a higher frequency. |
| WahTop | 0 – 100 | 72 | The upper end of the wah sweep, reached with a strong enough input. Higher values move it to a higher frequency. |
| LFO Rate | 0.02 – 20 Hz | 3.22 Hz | Speed of the sweep in cycles per second. |
| LFO Phase | -180 / -90 / 0 | -180 | Phase of the right channel's sweep relative to the left. At 0 both channels move together; at -180 they are half a cycle apart. |
| DryWet | 0 – 100 % | 70 % | Balance between the original sound and the wah sound. |

- The depth of the sweep follows the input level. Quiet input gives a narrower sweep, and louder input opens it up toward WahTop.
- The level detection responds slowly by design, so the wah grows over several sweeps instead of jumping on each note.

---

## Signal Flow

```
Input ──┬──────────────→ Resonant Wah Filter ──→ DryWet ──→ Output
        │                        ↑                  ↑
        │              LFO (Rate / Phase)           │
        │                        ×                  │
        ├──→ Envelope Follower ──┘                  │
        │     (WahBottom – WahTop)                  │
        └───────────────── Dry ─────────────────────┘
```

An LFO sweeps the filter between WahBottom and WahTop, and an envelope follower scales the depth of that sweep by the input level.  
A mono input is sent to both channels, so LFO Phase can spread it across the stereo field on a track with stereo output.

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

SimpleAutoWahは、レゾナンスのあるフィルターをLFOで動かし、その深さが演奏の音量に追従するステレオオートワウです。  
ワウの範囲、動く速さ、左右の動きの関係、エフェクトの量を設定して使います。  
音が入るとワウがゆっくり開いていき、音が減ると落ち着いていきます。

---

## パラメータ

| パラメータ | 範囲 | 初期値 | 説明 |
|----------|------|--------|------|
| WahBottom | 0 – 100 | 24 | ワウが動く範囲の下端。値を上げると高い周波数になる |
| WahTop | 0 – 100 | 72 | ワウが動く範囲の上端。十分な入力音量のときにここまで開く。値を上げると高い周波数になる |
| LFO Rate | 0.02 – 20 Hz | 3.22 Hz | 1秒あたりの往復回数 |
| LFO Phase | -180 / -90 / 0 | -180 | 左に対する右チャンネルの動きの位相。0では左右が一緒に動き、-180では半周期ずれて動く |
| DryWet | 0 – 100 % | 70 % | 原音とワウ音のバランス |

- ワウの深さは入力の音量に追従します。小さい音では狭く動き、大きい音ではWahTopに向かって開きます。
- 音量検出はゆっくり応答する設計です。1音ごとに跳ねず、何周期かかけてワウが育っていきます。

---

## 信号フロー

```
入力 ──┬──────────────→ ワウフィルター ──→ DryWet ──→ 出力
       │                      ↑               ↑
       │              LFO（Rate / Phase）     │
       │                      ×               │
       ├──→ エンベロープ検出 ──┘              │
       │     （WahBottom – WahTop）           │
       └──────────────── 原音 ────────────────┘
```

LFOがWahBottomからWahTopの間でフィルターを動かし、その深さにエンベロープ検出が入力の音量を掛けます。  
モノラル入力は左右両方に送るため、ステレオ出力のトラックではLFO Phaseで左右に広げられます。

---

## 動作環境

- macOS 13.5 以降
- iOS 15.5 以降
- AUv3対応：Logic Pro、GarageBand

---

## サポート

お問い合わせはこちらまでメールをお送りください：

**contact@knaka.net**
