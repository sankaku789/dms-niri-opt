# dms-niri-opt (Arch PKGBUILD + Patches)

Arch / CachyOS 向けのパッチ適用 `PKGBUILD` セット。
`QTBASE=0`（純 Go ビルド）でシステムの `dux-qt-base`（`libdux-qt-base.so.0`）を使うため、C++/Qt6/CMake 系のビルド依存なしで数秒でビルドできる。

## 構成

- `dms-niri-opt-git/`: `duxlabs-dev/dux-shell` + `niri-opt.patch`（verified base: `8f0b2450`）
- `dux-greeter-niri-opt-git/`: `duxlabs-dev/dux-greeter` + `niri-opt.patch`（verified base: `3e99d86`）

## 使い方（fish）

1. システムに `dux-qt-base`（`libdux-qt-base.so.0`）が入っていることを確認：
   ```fish
   ldconfig -p | grep dux-qt-base
   ```
2. 各ディレクトリでビルド＆インストール：
   ```fish
   cd dms-niri-opt-git && makepkg -si
   cd ../dux-greeter-niri-opt-git && makepkg -si
   ```
3. 以前手動 `make install` で `/usr/local/bin` に入れたバイナリが残っている場合は削除：
   ```fish
   sudo rm -f /usr/local/bin/dms /usr/local/bin/dms-greeter
   systemctl --user daemon-reload
   ```

## upstream 追従とコンフリクト時

- 通常更新は各ディレクトリで `makepkg -Csi` を実行するだけ。
- upstream が進んでパッチが当たらなくなった場合は、各 `PKGBUILD` のコメントアウトされている `#commit=...` 行を有効にして一時的にピン留めするか、パッチを更新する。
