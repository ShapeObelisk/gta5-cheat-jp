<div align="center">

# GTA5 チート

**GTA5 用の外部チート。プロセスに書き込まず、オーバーレイだけで動きます。**

<p><a href="https://github.com/ShapeObelisk/gta5-cheat-jp/releases/latest"><img src="https://img.shields.io/badge/%E3%83%80%E3%82%A6%E3%83%B3%E3%83%AD%E3%83%BC%E3%83%89-1.4.2-f5c542?style=for-the-badge&logoColor=0d1117" alt="ダウンロード"></a></p>

パスワード <code>A41Zynr7Lp</code>

![platform](https://img.shields.io/badge/platform-Windows%2010%20%2F%2011%20x64-0d1117?style=flat-square)
![build](https://img.shields.io/badge/build-1.4.2-f5c542?style=flat-square)
![mode](https://img.shields.io/badge/mode-external-0d1117?style=flat-square)
![dll](https://img.shields.io/badge/DLL%20injection-not%20required-2ea043?style=flat-square)

</div>

---

## 画面

![menu](img/menu.png)

---

## 機能

- **Aimbot** — ボーン指定（head / neck / chest）、スムージングと FOV の調整付き
- **ESP** — プレイヤーの枠、距離、HP バー。壁越しでも表示されます
- **レーダー** — 別ウィンドウなし、画面内に重ねて表示
- **跳弾** — 壁撃ちの角度を表示
- **No recoil** — リコイルを切ります
- **プロファイル** — 設定を名前付きで保存、ゲーム再起動後も残ります

外部方式なので、ゲーム本体のファイルには触りません。アンチチートのアップデート後でも、
ゲーム側のパッチに追随するのはメモリのオフセットだけです。

---

## 動作環境

| | |
|---|---|
| OS | Windows 10 / 11 x64 |
| ゲーム | GTA5（Steam / Epic / Rockstar 版） |
| モード | ウィンドウ / ボーダーレス（フルスクリーン排他は不可） |
| 権限 | 管理者として実行 |
| 追加 | .NET 8 ランタイムは同梱、別途インストール不要 |

---

## ダウンロード

**[最新ビルドを取得](https://github.com/ShapeObelisk/gta5-cheat-jp/releases/latest)**

配布物はアーカイブです。**パスワードは `A41Zynr7Lp`**、README の下に SHA-256 も置いてあります。

1. アーカイブを取得して、空のフォルダに展開します
2. `GTA5_menu_1.4.2.exe` を**管理者として実行**
3. ゲームを起動し、`INSERT` でメニューを開閉

詳しい手順は [docs/INSTALL.md](docs/INSTALL.md)、よくある質問は [docs/FAQ.md](docs/FAQ.md)。

> アーカイブのパスワードは上に書いたとおりです。展開後もフォルダは消さずに残してください。
> 設定とログは exe の隣に作られます。

---

## チェックサム

```
SHA-256: リリースノートに記載
```

展開後にハッシュを確認したい場合は、リリースノートの値と突き合わせてください。

---

## 更新履歴

### 1.4.2
- パッチ後にレーダーの一部が描画されない問題を修正
- スムージングの上限を 12.0 まで拡張

### 1.4.0
- プロファイル保存を追加
- FOV 円のプレビューを追加

過去分は [CHANGELOG.md](CHANGELOG.md)。

---

## 既知の制限

- フルスクリーン排他モードではオーバーレイが消えます。ボーダーレスにしてください。
- 解像度を変えた直後は、メニューを一度開き直すまで枠の位置がずれることがあります。
- オンラインで使用する場合、アカウントの状態は自己責任でお願いします。

---

## ライセンス

MIT。ビルドスクリプトと設定の雛形は自由に使って構いません。
