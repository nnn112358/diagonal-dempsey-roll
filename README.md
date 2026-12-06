# Diagonal Dempsey Roll — Pure HTML Canvas & Trigonometry

HTML Canvas と純粋な三角関数（`sin` / `cos` / `atan2` / `acos`）のみで描画した、**ダイアゴナル・デンプシーロール（斜め `∞` ウィービング）＋ デンプシーアッパーカット** のリアルタイム・キネマティクスデモです。外部ライブラリ・サーバー不要の単一 HTML ファイルで動作します。

▶ **Live Demo (GitHub Pages)**: [diagonal_dempsey_roll.html](https://nnn112358.github.io/diagonal-dempsey-roll/diagonal_dempsey_roll.html)

## 主な機能
- **ダイアゴナル・デンプシーロール (`∞` 回転行列)**
  - リサージュ 1:2 曲線 `(u = A·sin θ, v = B·sin 2θ)` に 2 次元回転行列 `R(α)` を適用し、任意の斜め角（`-90° 〜 +90°`）で `∞` 軌跡と発光トレイルを描画。
- **デンプシーアッパーカット**
  - `Space` キー（または `Uppercut [Space]` ボタン）で、低く溜めてから肘を畳んで突き上げる J 字軌道のアッパーカットを発動。
  - `Auto Upper: Off / On` で自動アッパーカットの切り替えが可能。
- **脚部 2 ボーン IK（余弦定理）**
  - `acos` / `atan2` による外向きクラウチングスタンスのリアルタイム逆運動学と踵ピボット動作。
- **リアルタイム操作 UI**
  - `振幅`（`0.35x 〜 2.00x`）、`斜め角`（`-90° 〜 +90°` スライダー＋数値入力）、`速さ`（`40 〜 240 BPM`）、`Phase` スクラブ、`Trig Formulas` 数式モニタ、`Jet Synth`（Web Audio 合成音）。
- **MP4 録画保存 (`● REC MP4`)**
  - ブラウザ標準の `MediaRecorder` + `canvas.captureStream(30)`（H.264 MP4）でキャンバス映像をそのままローカル保存。

## 使い方
ブラウザで `diagonal_dempsey_roll.html` を直接開くか、上記の GitHub Pages リンクからそのまま実行できます。

## Inspiration
[@GOROman](https://x.com/GOROman) 氏の投稿（ https://x.com/GOROman/status/2129480361373818947 ）にインスパイアを受けて作成しました。
