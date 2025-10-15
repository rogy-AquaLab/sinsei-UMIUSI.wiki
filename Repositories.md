## 回路

- https://github.com/rogy-AquaLab/sinsei_UMIUSI_pcb

## 制御

以下の3つをラズパイ側で実行。

- https://github.com/rogy-AquaLab/sinsei_UMIUSI_control
  - `ros2_control`を使う部分。ハードウェア周りの実装
- https://github.com/rogy-AquaLab/sinsei_UMIUSI_core
  - 状態遷移の管理など、主なロジック処理
- https://github.com/rogy-AquaLab/sinsei_UMIUSI_ui
  - PC用の操作画面（Webページ）をホストするサーバーを立てる

### その他

- https://github.com/rogy-AquaLab/sinsei_UMIUSI_description