# SimpleAutoPan

AUv3 Auto Pan Effect Plugin for macOS and iOS

---

## Overview

SimpleAutoPan moves your sound between left and right with a smooth sine wave.  
Three controls are all you need: how wide it moves, how fast it moves, and whether it follows the tempo of your host.  
With BPM sync on, each cycle is set as a note value from 8 bars down to 1/16 triplet, and the movement stays aligned with the song position.

---

## Parameters

| Parameter | Range | Default | Description |
|-----------|-------|---------|-------------|
| DEPTH | 0 – 100 % | 100 % | How far the sound moves. At 100 % it travels fully from left to right; at 0 % the sound is unchanged. |
| RATE (BPM SW ON) | 8 Bars – 1/16T | 2 Bars | Length of one left-right cycle: 8 Bars, 6 Bars, 4 Bars, 3 Bars, 2 Bars, 1.5 Bars, 1 Bar, 1/2., 1/2, 1/4., 1/2T, 1/4, 1/8., 1/4T, 1/8, 1/16., 1/8T, 1/16, 1/16T. A bar is counted as 4/4. |
| RATE (BPM SW OFF) | 0.02 – 20 Hz | 0.64 Hz | Speed of the movement in cycles per second. |
| BPM SW | ON / OFF | ON | Synchronizes the movement to the host tempo. |

- The waveform is a sine wave, and the output is the panned signal only.
- Panning works like a balance control: the side the sound moves toward stays at its original level and the opposite side is turned down, so the level never rises above the input.
- While the host is playing with BPM SW on, the movement follows the song position, so playback from the same point always sounds the same. While the host is stopped, it keeps moving at the current tempo.
- The standalone app has no host tempo and runs at 120 BPM.

---

## Signal Flow

```
Input L ──→ Gain L ──→ Output L
Input R ──→ Gain R ──→ Output R
              ↑
   Sine LFO (RATE / BPM SW) × DEPTH
```

A sine wave LFO moves the balance between the left and right channels.  
A mono input is sent to both channels before panning, so it can be moved across the stereo field on a track with stereo output.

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

SimpleAutoPanは、なめらかなサイン波で音を左右に動かすオートパンです。  
動きの幅、速さ、ホストのテンポに合わせるかどうかの3つを設定するだけで使えます。  
テンポ同期をONにすると、1周期を8小節から16分3連符までの音価で指定でき、動きは曲の位置に揃います。

---

## パラメータ

| パラメータ | 範囲 | 初期値 | 説明 |
|----------|------|--------|------|
| DEPTH | 0 – 100 % | 100 % | 音が動く幅。100 %で左端から右端まで動き、0 %では音は変化しない |
| RATE（BPM SW ON） | 8 Bars – 1/16T | 2 Bars | 左右1往復の長さ。8 Bars、6 Bars、4 Bars、3 Bars、2 Bars、1.5 Bars、1 Bar、1/2.、1/2、1/4.、1/2T、1/4、1/8.、1/4T、1/8、1/16.、1/8T、1/16、1/16T。1小節は4/4拍子として数える |
| RATE（BPM SW OFF） | 0.02 – 20 Hz | 0.64 Hz | 1秒あたりの往復回数 |
| BPM SW | ON / OFF | ON | 動きをホストのテンポに同期する |

- 波形はサイン波で、出力はパンをかけた音のみです。
- パンはバランス型です。音を寄せる側は元の音量のまま、反対側を絞るため、入力より音量が大きくなることはありません。
- BPM SWがONでホストが再生中のときは、動きが曲の位置に揃うため、同じ場所から再生すれば同じ動きになります。停止中は現在のテンポで動き続けます。
- アプリ単体で使う場合はホストのテンポがないため、120 BPMで動作します。

---

## 信号フロー

```
入力L ──→ ゲインL ──→ 出力L
入力R ──→ ゲインR ──→ 出力R
             ↑
   サイン波LFO（RATE / BPM SW）× DEPTH
```

サイン波のLFOが左右チャンネルのバランスを動かします。  
モノラル入力は左右両方に送ってからパンをかけるため、ステレオ出力のトラックでは左右に動かせます。

---

## 動作環境

- macOS 13.5 以降
- iOS 15.5 以降
- AUv3対応：Logic Pro、GarageBand

---

## サポート

お問い合わせはこちらまでメールをお送りください：

**contact@knaka.net**
