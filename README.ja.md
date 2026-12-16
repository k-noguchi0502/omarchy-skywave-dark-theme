# Skywave Dark

[English](README.md) · 日本語

深い紺色の背景に淡い青白の文字とスカイブルーのアクセントを合わせた [Omarchy](https://omarchy.org/) 用のダークテーマです。静止画と動画を合わせて10種類の壁紙を収録しています。

[Skywave Light](https://github.com/k-noguchi0502/omarchy-skywave-light-theme/blob/main/README.ja.md) · [Skywave Icons](https://github.com/k-noguchi0502/omarchy-skywave-icons/blob/main/README.ja.md)

![Skywave Dark のデスクトップ](preview.png)

## インストール

Omarchy 4.6.1 向けです。インストールするとテーマが適用されます。同名のテーマを手動で編集している場合は、先に `~/.config/omarchy/themes/skywave-dark` をバックアップしてください。

```sh
omarchy theme install https://github.com/k-noguchi0502/omarchy-skywave-dark-theme.git
```

導入済みのテーマに戻すには `omarchy theme set skywave-dark` を実行します。アイコンパックは別途インストールできます。

## 壁紙

![Skywave Dark の壁紙10種類。上段左から順に表示](wallpapers.jpg)

`omarchy theme bg-switcher` で一覧から選択、`omarchy theme bg next` で次の壁紙に切り替えます。ライト版も同じ並び順です。

| 壁紙 | 表示 |
| --- | --- |
| Omarchy Wave | 3.2秒のイントロの後に4Kの静止画 |
| Omarchy Wave Motion | 対角の波が動く4K動画（40秒） |
| Omarchy Wave Logo | 波に合わせてロゴの文字と色帯も動く4K動画（40秒） |
| Tidal | 6.5秒のイントロと12秒のループ |
| Glass Orbit | 光を透かすガラスの球体（4K静止画） |
| Blue Silk | 濃紺に青い光の曲線を重ねた静止画 |
| Sky Current | 光の糸が流れる動画（2560×1440、20秒） |
| Blue Swell | 青い波と水しぶき（4K静止画） |
| Moonlit Lake | 湖面の反射が揺れる動画（2560×1440、20秒） |
| Misty Peaks | 霧の山並みと針葉樹の森（4K静止画） |

イントロの有無は Omarchy の設定に従います。壁紙本体は [`backgrounds/`](backgrounds/)、対応するイントロとループはその中の `intros/` と `loops/` にあります。

## クレジット

Omarchy Wave のロゴには [Omarchy のワードマーク](https://omarchy.jp/brand/omarchy-wordmark.svg) を使用しています。Tidal は White の動画、Blue Silk は Lupine の `04-elegant-blue-wave.webp` をもとに、Skywave Light からダーク版の配色に調整しました。[Omarchy 由来の素材に関するライセンス](LICENSE-Omarchy)
