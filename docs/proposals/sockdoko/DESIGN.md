---
version: alpha
name: sockdoko
description: 靴下のドット絵から都道府県とテーマを当てるゲームの見た目
colors:
  primary: "#1F4E5F"
  on-primary: "#FFFFFF"
  surface: "#FAF7F0"
  on-surface: "#222222"
  correct: "#1E6B3A"
  near: "#8A5A00"
  wrong: "#A32D2D"
typography:
  title:
    fontFamily: DotGothic16
    fontSize: 28px
    fontWeight: 400
    lineHeight: 1.3
  body:
    fontFamily: sans-serif
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.6
rounded:
  none: 0px
  sm: 4px
spacing:
  sm: 8px
  md: 16px
  lg: 32px
components:
  page:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface}"
    typography: "{typography.body}"
  heading:
    textColor: "{colors.primary}"
    typography: "{typography.title}"
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.sm}"
    padding: 12px
  result-correct:
    backgroundColor: "{colors.correct}"
    textColor: "{colors.on-primary}"
  result-near:
    backgroundColor: "{colors.near}"
    textColor: "{colors.on-primary}"
  result-wrong:
    backgroundColor: "{colors.wrong}"
    textColor: "{colors.on-primary}"
---

# sockdoko

## Overview

主役は靴下のドット絵。画面は控えめにして、靴下の色が正しく見えるようにする。スマホの縦画面を基準にする。

## Colors

ここの色は画面の部品用。靴下の色はトークンにせず、県ごとのデータ(`socks.json`)の `palette` に持つ。
靴下の色にテーマやフィルターを掛けない。

## Typography

見出しはドット文字の DotGothic16、本文は端末の標準フォント。

## Layout

1列で、上から靴下、回答欄、ボタンの順。靴下の周りは `{spacing.lg}` 空ける。

## Elevation & Depth

影は使わない。

## Shapes

ドットは正方形で角丸なし(`shape-rendering="crispEdges"`)。拡大は整数倍にする。

## Components

- 靴下表示: 24×32 の格子を SVG で描く。背景は `{colors.surface}` 固定
- 地方ボタン: 8個を2列に並べる
- 結果表示: 色に加えて ⭕ △ ✕ と文字を必ず付ける

## Do's and Don'ts

- Do: 靴下の色は取得元を記録した値だけを使う
- Don't: 未確認の色を実物の色として表示しない
- Don't: 商品写真やロゴを使わない
