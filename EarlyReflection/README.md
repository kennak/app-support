# EarlyReflection

AUv3 Early Reflection Effect Plugin for macOS and iOS

---

## Overview

EarlyReflection adds the first reflections of a room to your sound — the short, distinct echoes that tell the ear how close the walls are.  
Twenty reflections are placed in time and across the stereo field by the selected pattern, and a diffusion stage blends them into a smooth, natural space.  
Use it to give a dry track a sense of place without a long reverb tail, in a simple six-knob layout.

---

## Parameters

| Parameter | Range | Default | Description |
|-----------|-------|---------|-------------|
| HI DAMP | 200 Hz – 20 kHz | 8.0 kHz | Cutoff of the low-pass filter on the signal sent to the reflections. Lower values give darker reflections. |
| TYPE | Normal / Tight / Wide / NearSide | Tight | Reflection pattern. Each type has its own timing, level and stereo placement of the reflections. |
| TIME | 10 – 800 ms | 140 ms | Length over which the reflections are spread. Longer values give a larger space. |
| DIFF SIZE | 1 – 100 % | 46 % | Size of the diffusion that blends the reflections. Larger values give a smoother, wider blur. |
| DIFF LEVEL | 0 – 100 % | 22 % | Amount of the diffused sound added to the reflections. |
| MIX | 0 – 100 % | 30 % | Balance between dry and effect signal. 50 % gives both at equal level; 100 % gives effect signal only. |

- A pre-delay of 10 ms and a low cut of 50 Hz are fixed.

---

## Signal Flow

```
Input → Low Cut 50 Hz → High Damp (HI DAMP) → Pre-Delay 10 ms → 20 Reflections (TYPE / TIME) ─┬──────────────────────────┬→ Mix (MIX) → Output
                                                                                               └→ Diffusion (DIFF SIZE) → DIFF LEVEL ┘
```

The left and right inputs are combined and filtered, then read out from a delay line as twenty reflections.  
The timing of each reflection is set by TYPE and scaled by TIME; each reflection has its own level and is panned between left and right.  
The reflections are also passed through two chains of all-pass filters, one for each side, which smear them into a diffuse sound. DIFF SIZE sets the length of these filters and DIFF LEVEL sets how much of this sound is added.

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

EarlyReflectionは、部屋の初期反射音を加えるプラグインです。初期反射音とは、壁との距離感を耳に伝える、短くはっきりした最初の反射のことです。  
選んだパターンに従って20本の反射音を時間とステレオ空間に配置し、拡散処理でなめらかで自然な空間にまとめます。  
長い残響を付けずに、ドライなトラックに空間の存在感を与えられます。操作は6つのノブだけのシンプルな構成です。

---

## パラメータ

| パラメータ | 範囲 | 初期値 | 説明 |
|----------|------|--------|------|
| HI DAMP | 200 Hz – 20 kHz | 8.0 kHz | 反射音へ送る信号にかかるローパスフィルタのカットオフ。下げるほど暗い反射音になる |
| TYPE | Normal / Tight / Wide / NearSide | Tight | 反射パターン。タイプごとに反射音のタイミング・レベル・左右の配置が異なる |
| TIME | 10 – 800 ms | 140 ms | 反射音が広がる時間の長さ。長くするほど広い空間になる |
| DIFF SIZE | 1 – 100 % | 46 % | 反射音をなじませる拡散の大きさ。大きくするほどなめらかに広がる |
| DIFF LEVEL | 0 – 100 % | 22 % | 反射音に加える拡散音の量 |
| MIX | 0 – 100 % | 30 % | 原音とエフェクト音のバランス。50 %で両方が同じレベル、100 %でエフェクト音のみ |

- プリディレイ10 msとローカット50 Hzは固定です。

---

## 信号フロー

```
入力 → ローカット 50 Hz → ハイダンプ（HI DAMP）→ プリディレイ 10 ms → 20本の反射音（TYPE / TIME）─┬───────────────────────────┬→ ミックス（MIX）→ 出力
                                                                                              └→ 拡散（DIFF SIZE）→ DIFF LEVEL ┘
```

左右の入力をまとめてフィルタを通し、ディレイラインから20本の反射音として読み出します。  
各反射音のタイミングはTYPEで決まり、TIMEで全体の長さが変わります。反射音ごとにレベルが異なり、左右に振り分けられます。  
反射音は左右それぞれ1系統のオールパスフィルタ列にも送られ、拡散した音になります。DIFF SIZEがこのフィルタの長さを、DIFF LEVELが加える量を決めます。

---

## 動作環境

- macOS 13 以降
- iOS 16 以降
- AUv3対応：Logic Pro、GarageBand

---

## サポート

お問い合わせはこちらまでメールをお送りください：

**contact@knaka.net**
