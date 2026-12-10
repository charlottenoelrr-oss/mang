# Mang(Minecraft 26.3 / Fabric)

アモアス系の人狼ゲームのサーバー用パック。packwiz で配る。
**MOD はサーバーだけ**。遊ぶ人はバニラの 26.3 でそのままつなぐ。

## MOD の置き場所
```
RequiredMods/ServerOnlys/<カテゴリ>/   サーバーだけ(パックが入れて、更新もする)
mods/                                  各自(パックは触らない)
```
- 名前が `_` か `.` で始まるフォルダ・ファイルは読まない
- 起動の直前に `VanillaManager.jar` が読む jar を選び、サーバーは
  `-Dfabric.addMods=@.vanillamanager/mods.txt -Dfabric.modsFolder=.vanillamanager/mods` でそれだけを読む
