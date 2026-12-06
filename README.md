# 梦境方块岛

原创的美漫风方块沙盒小游戏：在小岛上挖方块、盖房子，找回 10 颗星星碎片（地面 / 树顶 / 地底），回到红白灯塔把它点亮。

- 引擎改编自开源项目 [minecraft-threejs](https://github.com/vyse12138/minecraft-threejs)（MIT 协议，见 LICENSE）。原项目附带的游戏贴图、音效、音乐、字体都已删除，现在的方块贴图由 `src/art/textures.ts` 用代码画出，音效和音乐由 `src/audio/index.ts` 现场合成。
- 运行：`npm install`，然后 `npm run dev`；构建：`npm run build`。
- 主要代码：`src/terrain/world.ts`（方块种类和天然地形规则）、`src/game/quest.ts`（星星碎片和灯塔）、`src/game/inventory.ts`（背包）、`src/game/hud.ts`（屏幕提示）。
