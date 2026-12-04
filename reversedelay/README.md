# ReverseDelay

AUv3 Reverse Delay Effect Plugin for macOS and iOS

---

## Overview

ReverseDelay plays your sound backwards as delay repeats.  
Each phrase you play is captured for one delay time and then played back in reverse, so notes swell in from silence and their attacks arrive at the end — the classic reverse-delay sound of guitar pedals, in a simple six-knob layout.  
The delay time can be set freely or synced to the host tempo, and the input sensitivity lets each new note restart the reversed segment so the repeats follow your playing.

---

## Parameters

| Parameter | Range | Default | Description |
|-----------|-------|---------|-------------|
| TIME | 100 – 5000 ms | 500 ms | Length of each reversed segment. Disabled while SYNC is not Off. |
| SYNC | Off / 1/8 / 1/4T / 1/8d / 1/4 / 1/4d / 1/2 / 1/2d / 1 | Off | Sets the segment length as a note value of the host tempo. Off uses TIME. |
| REPEATS | 0 – 95 % | 20 % | Amount of the reversed signal fed back for further repeats. |
| TONE | 1.5 – 16 kHz | 8.0 kHz | Cutoff of the low-pass filter on the repeats. Lower values give darker repeats. |
| SENS | 0 – 100 | 50 | Input sensitivity. Higher values let quieter notes start a new reversed segment and be captured. |
| MIX | 0 – 100 % | 50 % | Balance between dry and reversed signal. 50 % gives both at equal level; 100 % gives reversed signal only. |

### SYNC note values

| Value | Note |
|-------|------|
| 1/8 | Eighth note |
| 1/4T | Quarter-note triplet |
| 1/8d | Dotted eighth note |
| 1/4 | Quarter note |
| 1/4d | Dotted quarter note |
| 1/2 | Half note |
| 1/2d | Dotted half note |
| 1 | Whole note |

- The segment length is limited to 5 seconds, also when SYNC is used.
- The tempo is read from the host. The standalone app uses 120 BPM.

---

## Signal Flow

```
Input → Sensitivity Gate (SENS) → Reverse Delay (TIME / SYNC) → Tone (TONE) + Low Cut 80 Hz → Mix (MIX) → Output
                                        ↑                                                  │
                                        └──────────────────── REPEATS ─────────────────────┘
```

The input is written into the delay line and read back in reverse, one segment at a time.  
When the input rises above the level set by SENS, a new segment starts, so the reversed repeats line up with the notes you play. Without a new note, segments continue one after another at the set length.  
A note is captured during the segment in which it is played and is heard reversed in the following segment; its attack therefore arrives about two delay times after it was played.  
The repeats pass through the TONE low-pass filter and a fixed 80 Hz low cut before being fed back, so repeated passes become gradually darker and keep low frequencies from building up.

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

ReverseDelayは、演奏した音を逆再生してディレイとして返すプラグインです。  
演奏したフレーズをディレイタイム1つ分ずつ取り込み、逆向きに再生します。音が無音からふくらむように現れ、アタックが最後に来る、ギター用エフェクターでおなじみのリバースディレイのサウンドを、6つのノブだけのシンプルな構成で使えます。  
ディレイタイムは自由に設定することも、ホストのテンポに同期させることもできます。入力感度の設定により、新しい音を弾くたびに逆再生の区間が始まり直すため、繰り返しが演奏に追従します。

---

## パラメータ

| パラメータ | 範囲 | 初期値 | 説明 |
|----------|------|--------|------|
| TIME | 100 – 5000 ms | 500 ms | 逆再生する区間の長さ。SYNCがOff以外のときは使われない |
| SYNC | Off / 1/8 / 1/4T / 1/8d / 1/4 / 1/4d / 1/2 / 1/2d / 1 | Off | 区間の長さをホストのテンポに対する音符で指定する。OffのときはTIMEを使う |
| REPEATS | 0 – 95 % | 20 % | 逆再生音をフィードバックして繰り返す量 |
| TONE | 1.5 – 16 kHz | 8.0 kHz | 繰り返し音にかかるローパスフィルタのカットオフ。下げるほど暗い音になる |
| SENS | 0 – 100 | 50 | 入力感度。上げるほど小さな音でも新しい区間が始まり、取り込まれる |
| MIX | 0 – 100 % | 50 % | 原音と逆再生音のバランス。50 %で両方が同じレベル、100 %で逆再生音のみ |

### SYNCの音符

| 値 | 音符 |
|----|------|
| 1/8 | 8分音符 |
| 1/4T | 4分3連符 |
| 1/8d | 付点8分音符 |
| 1/4 | 4分音符 |
| 1/4d | 付点4分音符 |
| 1/2 | 2分音符 |
| 1/2d | 付点2分音符 |
| 1 | 全音符 |

- 区間の長さはSYNC使用時も含めて最大5秒です。
- テンポはホストから取得します。スタンドアローンアプリでは120 BPMです。

---

## 信号フロー

```
入力 → 感度ゲート（SENS）→ リバースディレイ（TIME / SYNC）→ トーン（TONE）+ ローカット 80 Hz → ミックス（MIX）→ 出力
                                   ↑                                                     │
                                   └────────────────────── REPEATS ──────────────────────┘
```

入力はディレイラインに書き込まれ、区間ごとに逆向きに読み出されます。  
入力がSENSで決まるレベルを超えると新しい区間が始まるため、逆再生の繰り返しが演奏した音に揃います。新しい音がなければ、設定した長さで区間が続いていきます。  
音は弾いた区間で取り込まれ、次の区間で逆再生されます。そのため、元の音のアタックは弾いてからディレイタイムの約2倍後に聞こえます。  
繰り返し音はTONEのローパスフィルタと80 Hz固定のローカットを通ってからフィードバックされるため、繰り返すほど少しずつ暗くなり、低域がたまりません。

---

## 動作環境

- macOS 13 以降
- iOS 16 以降
- AUv3対応：Logic Pro、GarageBand

---

## サポート

お問い合わせはこちらまでメールをお送りください：

**contact@knaka.net**
