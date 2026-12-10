# SimpleNoiseGate

AUv3 Noise Gate Effect Plugin for macOS and iOS

---

## Overview

SimpleNoiseGate removes hiss, hum and amp noise in the gaps between notes, while letting your playing through untouched.  
Its four-knob layout follows the noise gate pedals guitarists know: set the threshold, choose how quickly the sound fades out, and decide how much of the noise floor to keep.  
A built-in low cut keeps rumble and low-frequency hum from opening the gate, so it reacts to your playing and not to the noise.

---

## Parameters

| Parameter | Range | Default | Description |
|-----------|-------|---------|-------------|
| LOW CUT | OFF / 50 Hz / 80 Hz / 160 Hz / 300 Hz | 80 Hz | Cutoff of the high-pass filter applied before the gate. It affects both the sound and the level detection, so low-frequency hum is less likely to open the gate. OFF still removes DC and subsonic content below about 25 Hz. |
| THRESHOLD | -55 – -2 dB | -35 dB | Level above which the gate opens. Lower values let quieter sounds through. The gate closes 1 dB below this level, which prevents chattering around the threshold. |
| DECAY | 1 – 5000 ms | 450 ms | How long the sound takes to fade out after the signal falls below the threshold. Short values cut tightly; long values let notes ring out naturally. |
| REDUCTION | -inf – -6 dB | -inf dB | Level of the signal while the gate is closed. -inf mutes completely; higher values only lower the noise, for a more natural result. |

- Attack (3 ms) and hold (70 ms) are fixed.
- The left and right channels are detected together and receive the same gain, so the stereo image does not shift.

---

## Signal Flow

```
Input → Low Cut (LOW CUT) ─┬──────────────────────────────────────────────────────────┴→ Gate → Output
                           └→ Level Detection (THRESHOLD) → Gain (DECAY / REDUCTION) ─┘
```

The input passes through the low cut filter first.  
The level of the filtered signal (left and right combined) is followed with a short hold, and compared with THRESHOLD to decide whether the gate is open or closed.  
When the gate closes, the gain falls toward the REDUCTION level over the time set by DECAY; when it opens again, the gain returns to full level within 3 ms.

---

## Compatibility

- macOS 13 or later
- iOS 16 or later
- AUv3 compatible: Logic Pro, GarageBand

---

## Support

For support and inquiries, please contact us at:

**contact@knaka.net**

---

## 概要

SimpleNoiseGateは、演奏の合間に出るヒスノイズ・ハムノイズ・アンプのノイズを取り除き、演奏そのものはそのまま通すノイズゲートです。  
ギタリストになじみのあるノイズゲートペダルにならった4ノブ構成で、スレッショルド、音が消えるまでの速さ、閉じたときにどこまで下げるかを設定するだけで使えます。  
ローカットを内蔵しているため、低域のハムやランブルでゲートが開いてしまうことがなく、ノイズではなく演奏に反応します。

---

## パラメータ

| パラメータ | 範囲 | 初期値 | 説明 |
|----------|------|--------|------|
| LOW CUT | OFF / 50 Hz / 80 Hz / 160 Hz / 300 Hz | 80 Hz | ゲートの前段にかかるハイパスフィルタのカットオフ。音とレベル検出の両方にかかるため、低域のハムでゲートが開きにくくなる。OFFでも約25 Hz以下の直流・超低域は取り除く |
| THRESHOLD | -55 – -2 dB | -35 dB | ゲートが開くレベル。下げるほど小さな音も通る。閉じるのはこのレベルより1 dB下で、スレッショルド付近でゲートが開閉を繰り返すのを防ぐ |
| DECAY | 1 – 5000 ms | 450 ms | 信号がスレッショルドを下回ってから音が消えるまでの時間。短くするとタイトに切れ、長くすると音の余韻が自然に残る |
| REDUCTION | -inf – -6 dB | -inf dB | ゲートが閉じているときの音量。-infで完全に消音し、上げるほどノイズを下げるだけの自然なかかり方になる |

- アタック（3 ms）とホールド（70 ms）は固定です。
- 左右チャンネルはまとめて検出し、同じゲインをかけるため、ステレオの定位は変わりません。

---

## 信号フロー

```
入力 → ローカット（LOW CUT） ─┬────────────────────────────────────────────────────────┴→ ゲート → 出力
                              └→ レベル検出（THRESHOLD）→ ゲイン（DECAY / REDUCTION） ─┘
```

入力はまずローカットフィルタを通ります。  
フィルタ後の信号（左右をまとめたもの）のレベルを短いホールド付きで追従し、THRESHOLDと比べてゲートの開閉を決めます。  
ゲートが閉じると、DECAYで設定した時間をかけてREDUCTIONのレベルまでゲインが下がります。再び開くと3 ms以内に元のレベルへ戻ります。

---

## 動作環境

- macOS 13 以降
- iOS 16 以降
- AUv3対応：Logic Pro、GarageBand

---

## サポート

お問い合わせはこちらまでメールをお送りください：

**contact@knaka.net**
