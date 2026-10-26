# macOS と Linux

> [!WARNING]
> **非公式・動作未確認です。** 配布している実行ファイル（`Poisora.exe`）は Windows 専用です。ソースコードは macOS / Linux でも動くように書いてありますが、作者は Windows 以外で動作を確認しておらず、サポート対象外です。

## ソースから起動する

Python 3.10 以降（Tkinter 付き）が必要です。

```sh
git clone https://github.com/BluishCat/poisora.git
cd poisora
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python bluesky_client.py
```

設定ファイル（`config.json` / `ui_config.json`）と `sound` フォルダは、`bluesky_client.py` と同じフォルダに作られます。

## 実行ファイルを作る

同じ環境で次を実行すると、その OS 用の実行ファイルを作れる可能性があります（未確認）。

```sh
pip install pyinstaller
pyinstaller Poisora.spec
```

## Windows 版との違い

| 項目 | macOS | Linux |
|---|---|---|
| パスワードの保存先 | キーチェーン | Secret Service（GNOME Keyring / KWallet など） |
| ショートカット | `Ctrl` に加えて `Cmd` も使える（`Cmd + V`、`Cmd + Enter`） | Windows と同じ |
| 右クリックメニュー | 右クリックのほか `Control + クリック` でも開ける | Windows と同じ |
| クリップボードからの画像貼り付け | そのまま使える | `xclip`（X11）または `wl-clipboard`（Wayland）が必要 |
| ドラッグ＆ドロップ | 対応（TkDND） | 対応（TkDND） |

不具合を見つけた場合は [Issues](https://github.com/BluishCat/poisora/issues) に書いていただけると助かりますが、対応できない場合があります。

---
前へ: [[画面の見方]] ｜ 次へ: [[タイムラインとタブ]]
