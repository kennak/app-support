# SimpleBlendBass

Analog + FM Synth Bass for macOS and iOS (standalone app and AUv3 instrument)

---

## Overview

SimpleBlendBass is a bass synthesizer that blends an analog modeling section with a 3-operator FM section.  
Pick one of 48 presets, then adjust the sound with a small set of controls. You can set the level of each section, swap the FM program, and change the analog oscillators to make your own combinations.

---

## Presets

Choose a preset from the list at the top, or step through them with the `<` `>` buttons. `Reset` returns to the values of the current preset.

| Category | Presets |
|----------|---------|
| Analog | Round, Classic Saw, Square Deep, Shark Punch, Acid, Sub Only, Fat Unison, Pluck, Dirty Drive, Zap, Legato Lead, Soft Pad Bass, Reese, Boom Sub, Octave Funk, Fifth Stab |
| FM | Rubber, Growl, Solid, Click, EPiano Bass, Electric, Finger, Slap, Clav, Mallet, Brassy, Organ, Pizz, Hollow, Reed, Vowel |
| Mix | Rubber Saw, Attack Layer, Growl Square, Solid Sub, Slap Synth, Bell Edge, Wide Unison, Poly Keys Bass, Picked, Xylo Sub, Klik House, Thud Boom, Funk Pulse, Drip Square, Hollow Reese, Swell Pad |

A preset also sets how the synth plays. Presets are monophonic, except Mix "Poly Keys Bass", which is polyphonic (up to 8 voices). Unison is used by Fat Unison, Reese, Wide Unison and Hollow Reese.

---

## Controls

### Analog

| Tab | Control | Range | Description |
|-----|---------|-------|-------------|
| Main | Cutoff | 20 – 18000 Hz | Cutoff frequency of the ladder filter |
| Main | Resonance | 0 – 1 | Emphasis around the cutoff frequency |
| Main | Env Amount | -8 – +8 oct | How far the envelope moves the cutoff |
| Main | Decay | 0.005 – 10 s | Decay time of the filter envelope |
| Main | Drive | 0 – 36 dB | Amount of clipping distortion |
| OSC1 – 3 | Wave | 5 types | Tri, Ramp (Shark), Saw, Sq 50%, Sq 80% |
| OSC1 – 3 | Semi | -48 – +48 | Pitch in semitones |
| OSC1 – 3 | Cent | -50 – +50 | Fine tuning |
| Mixer | OSC1 – 3 Level | 0 – 1 | Level of each oscillator |
| Mixer | Over Drive | 0 – 1 | Distortion in the mixer |
| Mixer | Feedback | 0 – 1 | Feeds the filter output back into the mixer |

### FM

| Tab | Control | Range | Description |
|-----|---------|-------|-------------|
| Main | Program | 1 – 140 | FM program. Step with `<` `>`, or press the name to choose from a list by category |
| Main | FM Cutoff | 20 – 18000 Hz | Cutoff frequency of the FM section filter |
| 3op | Op1 – 3 Level | -24 – +12 dB | Level of each operator, relative to the program. At -24 dB the operator is silent |
| 3op | Vel > Mod | 0 – 1 | How much velocity changes the modulation |

### Global

| Tab | Control | Range | Description |
|-----|---------|-------|-------------|
| Main | Analog Level | Off, up to +24 dB | Level of the analog section |
| Main | FM Level | Off, up to +24 dB | Level of the FM section |
| Main | Glide | 0 – 2 s | Time to slide between notes |
| Main | Volume | -36 – +12 dB | Output level, saved with each preset |
| LFO | Wave | Sin / Tri | LFO waveform |
| LFO | Freq | 0.1 – 20 Hz | LFO speed |
| LFO | Pitch Int | 0 – 12 semitones | Pitch modulation that is always applied |
| LFO | Vibrato Int | 0 – 500 cents | Vibrato added as you raise the modulation wheel |
| LFO | Fc Int | 0 – 4 oct | Filter modulation that is always applied |

### Top bar

| Control | Description |
|---------|-------------|
| MIDI Ch | Receive channel, Omni or 1 – 16. The default is Omni for the AUv3 and 1 for the standalone app |
| Hold | Holds notes, like a sustain pedal |
| Panic | Stops all sound immediately |

---

## Signal Flow

```
FM 3op ──→ Filter ───────────────────────────────────────────┐
                                                             (+) ──→ Output
OSC ×3 ──→ Mixer (Over Drive) ──→ Ladder Filter ──→ Drive ───┘
```

The output is mono. On a stereo track, the same signal is sent to left and right.

---

## MIDI

| Message | Action |
|---------|--------|
| Note On / Off | Play, with velocity |
| Pitch Bend | Bends the pitch (±2 semitones) |
| CC1 Modulation Wheel | Adds vibrato |
| CC64 Sustain | Sustain pedal |
| CC120 All Sound Off | Stops all sound immediately |
| CC121 Reset All Controllers | Resets sustain, pitch bend and modulation wheel |
| CC123 All Notes Off | Releases all notes |

---

## Using the App

**Standalone app**

- Play with the on-screen keyboard or a connected MIDI keyboard.
- On macOS, select your MIDI keyboard and audio device from the `Options` button.
- The app restores your last settings at the next launch. On macOS you can also save and load settings files from `Options`.
- On iOS in portrait orientation, scroll the controls sideways. In landscape orientation, all controls are shown.

**AUv3**

- Open the app once after installing it, then add SimpleBlendBass as an instrument in your host.
- The on-screen keyboard is not shown. Play with the host keyboard or a MIDI keyboard.
- Your settings are saved with the host project.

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

SimpleBlendBassは、アナログモデリングシンセと3オペレータのFMシンセを混ぜて音を作るベースシンセです。  
48のプリセットから選び、少ない操作で音を調整します。2つのシンセの音量を決め、FMプログラムを差し替え、アナログのオシレータを変えて、自分の組み合わせを作れます。

---

## プリセット

上部の一覧から選ぶか、`<` `>` ボタンで順に切り替えます。`Reset` で、現在のプリセットの値に戻ります。

| 分類 | プリセット |
|------|-----------|
| Analog | Round、Classic Saw、Square Deep、Shark Punch、Acid、Sub Only、Fat Unison、Pluck、Dirty Drive、Zap、Legato Lead、Soft Pad Bass、Reese、Boom Sub、Octave Funk、Fifth Stab |
| FM | Rubber、Growl、Solid、Click、EPiano Bass、Electric、Finger、Slap、Clav、Mallet、Brassy、Organ、Pizz、Hollow、Reed、Vowel |
| Mix | Rubber Saw、Attack Layer、Growl Square、Solid Sub、Slap Synth、Bell Edge、Wide Unison、Poly Keys Bass、Picked、Xylo Sub、Klik House、Thud Boom、Funk Pulse、Drip Square、Hollow Reese、Swell Pad |

鳴り方もプリセットが設定します。Mixの「Poly Keys Bass」はポリ(最大8声)、それ以外はモノです。Fat Unison、Reese、Wide Unison、Hollow Reeseはユニゾンで鳴ります。

---

## パラメータ

### Analog

| タブ | 項目 | 範囲 | 説明 |
|------|------|------|------|
| Main | Cutoff | 20 – 18000 Hz | ラダーフィルターのカットオフ周波数 |
| Main | Resonance | 0 – 1 | カットオフ周波数付近の強調 |
| Main | Env Amount | -8 – +8 oct | エンベロープがカットオフを動かす幅 |
| Main | Decay | 0.005 – 10 秒 | フィルターエンベロープのディケイ時間 |
| Main | Drive | 0 – 36 dB | クリップ歪みの量 |
| OSC1 – 3 | Wave | 5種類 | Tri、Ramp (Shark)、Saw、Sq 50%、Sq 80% |
| OSC1 – 3 | Semi | -48 – +48 | 半音単位の音程 |
| OSC1 – 3 | Cent | -50 – +50 | 微調整 |
| Mixer | OSC1 – 3 Level | 0 – 1 | 各オシレータの音量 |
| Mixer | Over Drive | 0 – 1 | ミキサーの歪み |
| Mixer | Feedback | 0 – 1 | フィルターの出力をミキサーへ戻す量 |

### FM

| タブ | 項目 | 範囲 | 説明 |
|------|------|------|------|
| Main | Program | 1 – 140 | FMプログラム。`<` `>` で前後へ移動、名前を押すと分類ごとの一覧から選択 |
| Main | FM Cutoff | 20 – 18000 Hz | FMシンセのフィルターのカットオフ周波数 |
| 3op | Op1 – 3 Level | -24 – +12 dB | プログラムを基準にした各オペレータの音量。-24 dBで無音 |
| 3op | Vel > Mod | 0 – 1 | 弾く強さで変調が変わる量 |

### Global

| タブ | 項目 | 範囲 | 説明 |
|------|------|------|------|
| Main | Analog Level | Off 〜 +24 dB | アナログシンセの音量 |
| Main | FM Level | Off 〜 +24 dB | FMシンセの音量 |
| Main | Glide | 0 – 2 秒 | 音から音へ滑る時間 |
| Main | Volume | -36 – +12 dB | 出力の音量。プリセットごとの値として持つ |
| LFO | Wave | Sin / Tri | LFOの波形 |
| LFO | Freq | 0.1 – 20 Hz | LFOの速さ |
| LFO | Pitch Int | 0 – 12 半音 | 常に掛かる音程の揺れ |
| LFO | Vibrato Int | 0 – 500 セント | モジュレーションホイールを上げた分だけ掛かるビブラート |
| LFO | Fc Int | 0 – 4 oct | 常に掛かるフィルターの揺れ |

### 上部の操作

| 項目 | 説明 |
|------|------|
| MIDI Ch | 受信チャンネル(Omni または 1 – 16)。初期値はAUv3がOmni、単体アプリが1 |
| Hold | サスティンペダルのように音を保持する |
| Panic | すべての音をすぐに止める |

---

## 信号フロー

```
FM 3op ──→ フィルター ──────────────────────────────────────────┐
                                                               (+) ──→ 出力
OSC ×3 ──→ ミキサー(Over Drive)──→ ラダーフィルター ──→ Drive ──┘
```

出力はモノラルです。ステレオトラックでは、左右に同じ音を出します。

---

## MIDI

| メッセージ | 動作 |
|-----------|------|
| Note On / Off | 発音(ベロシティ対応) |
| Pitch Bend | 音程を曲げる(±2半音) |
| CC1 モジュレーションホイール | ビブラートを加える |
| CC64 サスティン | サスティンペダル |
| CC120 All Sound Off | すべての音をすぐに止める |
| CC121 Reset All Controllers | サスティン、ピッチベンド、モジュレーションホイールを初期状態に戻す |
| CC123 All Notes Off | すべての音を離す |

---

## 使い方

**単体アプリ**

- 画面の鍵盤か、接続したMIDIキーボードで演奏します。
- macOSでは、`Options` ボタンからMIDIキーボードとオーディオデバイスを選びます。
- 次に起動したとき、前回の設定を復元します。macOSでは、`Options` から設定ファイルの保存と読み込みもできます。
- iOSの縦向きでは操作部を横にスクロールします。横向きでは全体を表示します。

**AUv3**

- インストール後にアプリを一度起動してから、ホストで音源としてSimpleBlendBassを追加します。
- 画面の鍵盤は表示しません。ホストの鍵盤かMIDIキーボードで演奏します。
- 設定はホストのプロジェクトに保存されます。

---

## 動作環境

- macOS 13.5 以降
- iOS 15.5 以降
- AUv3対応：Logic Pro、GarageBand

---

## サポート

お問い合わせはこちらまでメールをお送りください：

**contact@knaka.net**
