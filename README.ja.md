[简体中文](README.md) | [English](README.en.md) | **日本語**

# FragClean（破片クリーン）· ZBrush プラグイン

> こんにちは、FragClean です！ZBrush のサブツールからこっそり家出した小さな破片をひとつずつ見つけて片付けます。プリント用パーツをすっきりした状態で、安心してブーリアンへ送り出しましょう。

3D プリント用パーツのブーリアン演算の前に、サブツール内で本体から離れた細かい破片を自動で検出・削除します。
手作業の流れ（Solo → 穴を閉じる → Auto Groups → Ctrl+Shift で本体をクリック → Delete Hidden）をワンクリックで置き換えます。

![左側の破片が消え、本体が残る（Clean Current）](docs/media/FragClean.gif)

16 秒の実録 · FragClean v1.0.0 · ZBrush 2025.0.1 · [サンプルモデル](test/frag_test.obj)

[MP4](docs/media/FragClean.mp4) · [中国語字幕](docs/media/FragClean.zh-CN.srt) · [英語字幕](docs/media/FragClean.en.srt)

- **ZBrush 2022.0.5** と **ZBrush 2025.0.1** に対応（実機確認済み。2023 / 2024 は 2025 版をインストール、未確認）
- **中国語版**（Z插件 → 碎面清理）と **英語版**（ZPlugin → FragClean）があり、機能はまったく同じです。日本語 UI の ZBrush でも英語版を使えます
- 現在のサブツールだけ、または表示中のすべてのサブツールを一括処理できます
- まず「検出」で破片の数を確認（モデルは変更しません）し、納得してから「クリーン」を実行

> 便利だと思ったら ⭐ Star で応援してください！

## インストール

1. ダウンロードして解凍します（GitHub ページ右上の **Code → Download ZIP**、または Releases から）。
2. `install.bat` をダブルクリックし、**1 = 中国語** か **2 = 英語** を選びます。
   ZBrush が見つからない場合は、ZBrush のインストールフォルダをウィンドウにドラッグして Enter を押してください。
3. ZBrush を開き、**Ctrl+Shift+L** を押して `ZStartup\ZPlugs64\FragClean.txt` を一度読み込みます。以後は起動するたびに自動で読み込まれます。
4. 左側の **ZPlugin → FragClean** から使います。

## 使う前の注意

- **クリーンの前に ZTL を保存してください。**
- クリーン後は **レイヤー** と **モーフターゲット** が失われます。**UV・ポリグループ**、サブツール名、位置、フォルダは保持されます。
- サブディビジョンレベルのあるサブツールは処理できず、プラグインが警告します。先にサブディビジョンレベルを削除してください。
- ZBrush 起動後の最初のクリーンで「元に戻せない操作です」と表示されます。**「常に OK」** をクリックしてください。

完全な説明：[USER_GUIDE_EN.md](USER_GUIDE_EN.md)（英語）· [使用说明.md](使用说明.md)（中国語）

## 仕組み

サブツールを複製 → パーツに分割（Split To Parts）→ 各ピースの面数を数え、最大のものを本体とし、「保持比率 %」に達したピースも残す → 残りの破片を削除し、残すピースを結合 → OBJ を書き出して元のサブツールに読み戻します。

## 改造 / ビルド

プラグインのソースは `generate_plugin.py` で生成されます（ZScript のソースは純 ASCII である必要があり、中国語の文字列は実行時に `StrFromAsc` で組み立てます）：

```
python generate_plugin.py
```

`build/{zh,en}/{2025,2022}/FragClean.txt` が生成されます。`test/` にはテスト用の OBJ モデルがあります。

## ライセンス

[AGPL-3.0](LICENSE)
