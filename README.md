# Hitsuki46 RMK firmware

[Hitsuki46](https://booth.pm/ja/items/7886125)（XIAO nRF52840 Plus × 2）用の [RMK](https://github.com/rmk-rs/rmk) ファームウェア設定です。
[zmk-config-hitsuki46](https://github.com/yoshikina17/zmk-config-hitsuki46) のピン配置・キーマップを移植しています。Vial でキーマップを編集できます。

## ビルド

GitHub に push すると Actions が自動でビルドします（Actions タブ → 最新の実行 → Artifacts）。

- `Hitsuki46-central.uf2` … **右手**（PC と接続する側）
- `Hitsuki46-peripheral.uf2` … **左手**

## 書き込み

1. XIAO のリセットを素早く2回押す → USB ドライブが出る
2. 右手に central、左手に peripheral の uf2 をコピー
3. 左右は必ず同じビルドのものを書き込む

> ZMK から RMK に乗り換えると、RMK は SoftDevice の領域を上書きします。ZMK に戻す場合は ZMK 側を `nrf52840-nosd` snippet 付きでビルドしてください（RMK FAQ 参照）。
> PC 側に残っている古いペアリング情報は削除してから再ペアリングしてください。

## Vial

https://vial.rocks か Vial アプリで、USB 接続した右手側を開くと編集できます。
Bluetooth 関連は User キー（Vial 上は BT0 など）で割り当てます。

| キー | 動作 |
| --- | --- |
| BT0–BT2 (User0–2) | BLE プロファイル切替（5秒長押しで新規ペアリング） |
| Next BT / Prev BT (User3/4) | 次 / 前のプロファイル |
| Clear BT (User5) | 現在のプロファイルのペアリング解除 |
| Switch Output (User6) | USB / BLE 切替 |
| Clear Split (User7) | 左右のペアリング解除（5秒長押し） |

## ZMK 版との違い

- トラックボールは左右ともカーソル移動。動かすと MOUSE レイヤー(1)が 700ms 有効になります。
- 左トラボの常時スクロール、レイヤー5でのスクロール、xy_clipper は未移植（TOML だけでは設定できず、Rust コードが必要）。
- WS2812 LED と電池残量表示は無効（単三ニッケル水素の電圧は RMK の残量計算に合わないため）。
- Bluetooth プロファイルは 3 個（ZMK 版は 5 個）。「全プロファイル解除」の代わりに「左右のペアリング解除」を置いています。
- 無変換コンボ（P+BS）は無変換のみ送ります（レイヤー0に戻る動作はなし）。
