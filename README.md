# exec-guradのテスト用genpackアーティファクト

exec-guardメカニズムについては genpackの docs/exec-guard.md を参照

```
genpack # genpack.json5からアーティファクトをビルド
vm run --detach --wait-ssh execguard-$(uname -m).squashfs # テスト用アーティファクトのVMを起動
ssh root@vsock%$(vm cid execguard) # vsockでVMにログイン
touch /usr/bin/foobar # 拒否されるのが正しい
cp /usr/bin/ls .
./ls # 拒否されるのが正しい
exit # VMのSSHセッションを終了
vm stop -w execguard # テスト用アーティファクトのVMを終了(-wで停止までブロック)
```

`vm run`コマンドは -dを指定しない限りディスクレス(tmpfs overlay)での起動になるため、ファイルシステム上で行った変更は毎回揮発する。

## 自動テストスイート

上記の手作業の確認を自動化したスクリプトを `files/root/run-exec-guard-tests`
(VM内では `/root/run-exec-guard-tests`) に収録している。docs/exec-guard.md の
「防御範囲」表の各項目(ELF持ち込み実行・memfdファイルレス実行・.soのdlopen・
/usrのro化・auditログ記録)を検証し、すべて期待通りなら終了コード0を返す。

```
ssh root@vsock%$(vm cid execguard) /root/run-exec-guard-tests
```

## 機能追加などの作業方法

genpack-init 等の変更を試すときは、artifact local な overlay/ にローカルebuildを置いて反復する。
git-r3 で github から取得する代わりに、**作業中のソースツリーを ebuild の files/ に同梱(vendoring)し、
そこからビルドさせる**のが要点。これにより未コミットの変更をそのまま反映できる。

### セットアップ

1. `overlay/sys-apps/genpack-init/files/genpack-init/` に作業ツリーのソースを同梱する。
   生成物(vmlinux.h, *.skel.h, *.o, バイナリ)を巻き込まないよう git 管理対象だけをコピーする:

   ```sh
   cd ~/projects/genpack-init
   DEST=overlay/sys-apps/genpack-init/files/genpack-init   # artifact 側のパス
   git ls-files -z | tar --null -cf - -T - | tar -xf - -C "$DEST"
   ```

2. `overlay/sys-apps/genpack-init/genpack-init-<当日日付>.ebuild` を作る。git-r3 はやめ、
   `S` を WORKDIR に置いて `src_unpack()` で `${FILESDIR}/${PN}/` を `${S}` にコピーする
   (それ以外の src_compile/src_install は genpack-overlay 版を踏襲)。aux ファイル
   (99default_network_interface.py, exec_guard.rules)も files/ にコピーする。

3. `genpack.json5` に `binpkg_excludes: ["sys-apps/genpack-init"]` を入れ、バイナリキャッシュ
   から古いビルドが再利用されるのを防ぐ。

### 反復

- ソースを直して `git ls-files | tar ...` で再同梱 → ebuild を `-r1`, `-r2` と bump → `genpack`。
  リビジョンを上げないと Portage がインストール済みと見なして再ビルドしない。
- BPF のデバッグは `bpf_printk()` を仕込み、VM 内で `cat /sys/kernel/debug/tracing/trace_pipe`
  を見るのが速い。

### 書き戻し(最終化)

1. `~/projects/genpack-init` をコミットして push。
2. そのコミットIDで genpack-overlay の ebuild を当日日付に bump (旧版は削除)、
   `ebuild <ebuild> manifest` で Manifest 再生成してコミット・push。
3. artifact 側の overlay/ を削除する。**注意**: ローカルでビルドした `-rN` が Lower に
   インストール済みだと、`-rN > -r0` のため github の正式版(無印=-r0)が emerge されない。
   `genpack bash emerge --unmerge sys-apps/genpack-init` で一度外してから再ビルドする。
   (`binpkg_excludes` は次回のために残しておいてよい)
