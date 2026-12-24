# SimpleAutoWah

AUv3 Auto Wah Effect Plugin for macOS and iOS

---

## Overview

SimpleAutoWah is a stereo auto wah with two modes. Env makes the wah follow how hard you play. Env+LFO sweeps a resonant filter with an LFO, with the depth of the sweep following the level of your playing.  
Set the mode, the range of the wah, how sensitive it is to your playing, how fast it moves, how the left and right channels move against each other, and how much of the effect you hear.  
It comes with five presets, from a touch-sensitive wah to a slow sweep.

---

## Parameters

| Parameter | Range | Default | Description |
|-----------|-------|---------|-------------|
| Mode | Env / Env+LFO | Env+LFO | How the wah moves. See Modes below. |
| WahBottom | 0 – 100 | 24 | The lower end of the wah sweep. Higher values move it to a higher frequency. |
| WahTop | 0 – 100 | 72 | The upper end of the wah sweep, reached with a strong enough input. Higher values move it to a higher frequency. |
| Env Sens. | -30 – +10 dB | 0.0 dB | Input gain applied before the level of your playing is detected. Higher values open the wah with quieter playing; lower values need a stronger input. At 0 dB, an input of about -12 dBFS opens the wah fully. Loud or sustained sources work better with lower values. |
| LFO Rate | 0.02 – 20 Hz | 3.22 Hz | Speed of the sweep in cycles per second. Not used in Env mode. |
| LFO Phase | -180 / -90 / 0 | -180 | Phase of the right channel's sweep relative to the left. At 0 both channels move together; at -180 they are half a cycle apart. Not used in Env mode. |
| DryWet | 0 – 100 % | 70 % | Balance between the original sound and the wah sound. |

---

## Modes

| Mode | How the wah moves |
|------|-------------------|
| Env | The level of your playing alone moves the wah between WahBottom and WahTop. It follows each note quickly: the wah opens when you play harder and closes as the sound fades. The left and right channels move together, and LFO Rate and LFO Phase are dimmed because they are not used. |
| Env+LFO | An LFO sweeps the wah between WahBottom and WahTop, and the level of your playing sets the depth of that sweep. The level detection responds slowly by design, so the wah grows over several sweeps instead of jumping on each note. |

---

## Presets

Choose a preset from the host's preset list or with the < > buttons at the top left of the plugin.

| Preset | Mode | WahBottom | WahTop | Env Sens. | LFO Rate | DryWet |
|--------|------|-----------|--------|-----------|----------|--------|
| Default | Env+LFO | 24 | 72 | 0.0 dB | 3.22 Hz | 70 % |
| Touch Soft | Env | 16 | 79 | 0.0 dB | – | 80 % |
| Touch Medium | Env | 16 | 79 | -6.0 dB | – | 80 % |
| Touch Hard | Env | 12 | 87 | -12.0 dB | – | 80 % |
| Slow Wah | Env+LFO | 24 | 72 | 0.0 dB | 1.57 Hz | 70 % |

- A preset sets Mode, WahBottom, WahTop, Env Sens., LFO Rate, LFO Phase and DryWet. LFO Phase is -180 in every preset.
- Touch Soft, Touch Medium and Touch Hard differ only in Env Sens. Pick the one that matches the level of your input: Touch Soft for quiet playing, Touch Hard for loud or sustained sources.
- After choosing a preset, you can keep turning the knobs. The preset name stays as the starting point.

---

## Signal Flow

```
Input ──┬──────────────────→ Resonant Wah Filter ──→ DryWet ──→ Output
        │                            ↑                  ↑
        │            Env:      Envelope                 │
        │            Env+LFO:  Envelope × LFO (Rate / Phase)
        │                            ↑                  │
        ├──→ Env Sens. ──→ Envelope Follower            │
        │                     (WahBottom – WahTop)      │
        └───────────────────── Dry ─────────────────────┘
```

In Env mode, the envelope follower moves the filter between WahBottom and WahTop. In Env+LFO mode, an LFO sweeps the filter between them and the envelope follower scales the depth of that sweep by the input level.  
Env Sens. sets the gain in front of the envelope follower, so it changes how the wah responds without changing the sound that goes through the filter.  
A mono input is sent to both channels, so LFO Phase can spread it across the stereo field in Env+LFO mode on a track with stereo output.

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

SimpleAutoWahは、2つのモードを持つステレオオートワウです。Envは演奏の強さにワウが追従します。Env+LFOは、レゾナンスのあるフィルターをLFOで動かし、その深さが演奏の音量に追従します。  
モード、ワウの範囲、演奏への感度、動く速さ、左右の動きの関係、エフェクトの量を設定して使います。  
タッチに反応するワウから、ゆったりしたスイープまで、5つのプリセットを備えています。

---

## パラメータ

| パラメータ | 範囲 | 初期値 | 説明 |
|----------|------|--------|------|
| Mode | Env / Env+LFO | Env+LFO | ワウの動かし方。下の「モード」を参照 |
| WahBottom | 0 – 100 | 24 | ワウが動く範囲の下端。値を上げると高い周波数になる |
| WahTop | 0 – 100 | 72 | ワウが動く範囲の上端。十分な入力音量のときにここまで開く。値を上げると高い周波数になる |
| Env Sens. | -30 – +10 dB | 0.0 dB | 演奏の強さを検出する前に掛ける入力ゲイン。上げると小さな演奏でもワウが開き、下げると強く弾かないと開かない。0 dBでは約 -12 dBFS の入力で全開になる。音量が大きい音源や、長く伸びる音源では、下げたほうが合う |
| LFO Rate | 0.02 – 20 Hz | 3.22 Hz | 1秒あたりの往復回数。Envモードでは使われない |
| LFO Phase | -180 / -90 / 0 | -180 | 左に対する右チャンネルの動きの位相。0では左右が一緒に動き、-180では半周期ずれて動く。Envモードでは使われない |
| DryWet | 0 – 100 % | 70 % | 原音とワウ音のバランス |

---

## モード

| モード | ワウの動き |
|--------|-----------|
| Env | 演奏の強さだけで、WahBottomとWahTopの間でワウが動きます。1音ごとに素早く追従し、強く弾くと開き、音が減衰すると閉じます。左右は同じ動きになり、使われないLFO RateとLFO Phaseは薄く表示されます。 |
| Env+LFO | LFOがWahBottomとWahTopの間でワウを動かし、その深さを演奏の強さが決めます。音量検出はゆっくり応答する設計で、1音ごとに跳ねず、何周期かかけてワウが育っていきます。 |

---

## プリセット

ホストのプリセット一覧、またはプラグイン左上の < > ボタンで選びます。

| プリセット | Mode | WahBottom | WahTop | Env Sens. | LFO Rate | DryWet |
|-----------|------|-----------|--------|-----------|----------|--------|
| Default | Env+LFO | 24 | 72 | 0.0 dB | 3.22 Hz | 70 % |
| Touch Soft | Env | 16 | 79 | 0.0 dB | – | 80 % |
| Touch Medium | Env | 16 | 79 | -6.0 dB | – | 80 % |
| Touch Hard | Env | 12 | 87 | -12.0 dB | – | 80 % |
| Slow Wah | Env+LFO | 24 | 72 | 0.0 dB | 1.57 Hz | 70 % |

- プリセットは、Mode、WahBottom、WahTop、Env Sens.、LFO Rate、LFO Phase、DryWetを設定します。LFO Phaseは、どのプリセットも-180です。
- Touch Soft、Touch Medium、Touch HardはEnv Sens.だけが違います。入力の音量に合わせて選びます。小さな演奏にはTouch Soft、音量が大きい音源や長く伸びる音源にはTouch Hardが向いています。
- プリセットを選んだあとも、つまみを動かせます。プリセット名は出発点として残ります。

---

## 信号フロー

```
入力 ──┬──────────────────→ ワウフィルター ──→ DryWet ──→ 出力
       │                          ↑                ↑
       │          Env:      エンベロープ            │
       │          Env+LFO:  エンベロープ × LFO（Rate / Phase）
       │                          ↑                │
       ├──→ Env Sens. ──→ エンベロープ検出           │
       │                  （WahBottom – WahTop）     │
       └──────────────────── 原音 ─────────────────┘
```

Envモードでは、エンベロープ検出がWahBottomからWahTopの間でフィルターを動かします。Env+LFOモードでは、LFOがその間でフィルターを動かし、その深さにエンベロープ検出が入力の音量を掛けます。  
Env Sens.はエンベロープ検出の手前のゲインです。フィルターを通る音は変えずに、ワウの反応だけを変えます。  
モノラル入力は左右両方に送るため、ステレオ出力のトラックではEnv+LFOモードでLFO Phaseにより左右に広げられます。

---

## 動作環境

- macOS 13.5 以降
- iOS 15.5 以降
- AUv3対応：Logic Pro、GarageBand

---

## サポート

お問い合わせはこちらまでメールをお送りください：

**contact@knaka.net**
