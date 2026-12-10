# Mang(Minecraft 26.3 / Fabric)

アモアス系の人狼ゲームのサーバー用パック。packwiz で配る。
クライアントには軽量化(Sodium など)だけ。ゲームの仕組みはサーバーだけの MOD(TaskSystem)。

## 入り方
- Prism Launcher: `instance/Mang-instance.zip` をダウンロード → Prism で「インスタンスを追加」→「インポート」でその zip を選ぶ
  (Fabric 26.3。起動するたびにこのリポジトリから MOD を更新。マルチプレイの一覧に Mang `rensv.f5.si:32003` が入っている)
- 公式ランチャー: 起動ツール MangPlay(Windows)
- バニラの 26.3 のままでも入れる(軽量化が無いだけ)

## MOD の置き場所
```
RequiredMods/Both/<カテゴリ>/          サーバーとクライアントの両方
RequiredMods/Clients/<カテゴリ>/       クライアントだけ
RequiredMods/ServerOnlys/<カテゴリ>/   サーバーだけ
mods/                                  各自(パックは触らない)
```
- 名前が `_` か `.` で始まるフォルダ・ファイルは読まない
- 起動の直前に `VanillaManager.jar` が読む jar を選び、サーバーは
  `-Dfabric.addMods=@.vanillamanager/mods.txt -Dfabric.modsFolder=.vanillamanager/mods` でそれだけを読む
