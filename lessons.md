# lessons.md

## 2026-06-18 — ホットリロードが「最初の保存」以降効かない
**What happened**: `mdview <file>` のホットリロードが、`echo >> file`（in-place 追記）では
動くのに、エディタ保存後に効かなくなる。原因は watcher.py が `watchfiles.watch(filepath)` で
**単一ファイルを直接監視**していたこと。

**Why**: inotify はファイルパスではなく **inode** を監視する。vim/nvim/VSCode 等の標準的な保存
（temp 書き込み + rename = atomic save）はファイルの inode を差し替えるため、最初の保存後に
ウォッチが古い（削除済み）inode に取り残され、以降の変更を一切検知しなくなる。
nvim はデフォルト `backupcopy=auto` で通常ファイルを rename 方式で保存するので一発で踏む。
検知レイヤーのバグであり、通知パス（reload_flag ポーリング）や再描画（send_png は同一
image_id を毎回置換）は正常だった。WezTerm/kitty 非依存。

**Rule going forward**: 単一ファイルを監視したいときは **親ディレクトリを監視してパスで
フィルタ**する（inode 不変なので rename を跨いでも切れない）。watchfiles のディレクトリ監視は
デフォルト `recursive=True` なので必ず `recursive=False` を付ける——付けないと /tmp 配下の
`systemd-private-*` のようなアクセス不可サブツリーで PermissionError を起こし、watcher.py の
`except Exception: pass` に握りつぶされて無言で監視が死ぬ。

## 2026-07-06 — 縦長ドキュメントで cairo が "invalid value (typically too big)"
**What happened**: 長い .md を `mdview` で開くと、これまで動いていたのに突然
`cairo.Error: invalid value (typically too big) for the size of the input` で落ちるように
なった。renderer.py の pass-2（`_render_document`）がドキュメント全体を **1枚の縦長
ImageSurface** に描いており、`dev_h = round(total_height * zoom)` が育ってエラー。

**Why**: cairo の `ImageSurface` は **各辺 32767px が上限**（実測: 32767=OK, 32768=FAIL、
エラー文言が完全一致）。ファイルが伸びる／ズームを上げると device 高さがこの上限を超え、
`CAIRO_STATUS_INVALID_SIZE` を送出する。コード・端末・kitty とは無関係。

**Rule going forward**: cairo に丸ごと1サーフェスで描くときは 32767px 上限を常に意識する。
超えうる軸は**縦バンド分割**して描き PIL 上で連結する（`_rasterize`）。境界をまたぐノードは
両バンドに描いて cairo に端をクリップさせれば継ぎ目なく繋がる——`ctx.scale(z,z)` の後に
`ctx.translate(0, -band_y0/z)` でバンド先頭をデバイス原点へ合わせると、単一サーフェス版と
**ピクセル完全一致**する（ImageChops.difference の bbox=None で検証済み）。見出し・マッチ位置は
描画副作用に頼らず `positions` から一度だけ算出しないと、複数バンド描画で重複する。
