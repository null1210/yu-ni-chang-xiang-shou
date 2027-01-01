# 与你长相守整合包

Minecraft **26.3** / Fabric Loader **0.20.1** 联机客户端整合包，**367 个模组**，包含完整游戏配置、按键配置、资源包与光影，不含地图存档。

## 直接下载（v1.1.4）

### [YuNiChangXiangShou-26.3-Fabric-v1.1.4.mrpack](https://github.com/null1210/yu-ni-chang-xiang-shou/releases/download/v1.1.4/YuNiChangXiangShou-26.3-Fabric-v1.1.4.mrpack)

- 文件大小：815219810 字节（777.45 MiB）
- SHA-256：`39b58896d76a1cec4fc728d73cea7d89f6d683cde31b0d41c34349bc11f48b4c`

> 下载链接指向 GitHub Release 的 `.mrpack` 文件；把下载的文件拖进 Axolotl 即可导入为实例。

## v1.1.4 变更

- **启动修复**：移除 `kaleidoscope_compat-1.0.7-26.3-fabric.jar` 内置 `resourcepacks/always` 里 4 条引用已不存在物品的配方（`brewinandchewin:apple_turnover`、`glow_brownie`、`pumpkin_roll`、`raw_croissant`），修复注册表加载阶段 `Failed to parse ... from pack kaleidoscope_compat:always`；保留地契客户端入口 `com.plume.deed.DeedClient` 修复（`ClassNotFoundException`）、星露谷经济 `Item.Properties.setId` 修复（`Item id not set`）和地契元数据 `schemaVersion` 修复（`Incompatible mods found`）。
- **默认低配设置**：Mellow v3.5.1 光影、阴影距离 8 格，关闭 Immersive VFX 额外云雾/星点/泡沫和 Inventory/Item 粒子，帧数上限 165、垂直同步关。
- **地契系统**：70 张建筑蓝图，虚影预览、`]` 旋转、`[` 镜像、Shift/Ctrl+滚轮调整位置、Shift+右键放置、潜行+右键整体收回；`/buildingdeed list` 查看蓝图。
- **星露谷经济**：星之币钱包，`J` 打开商店，8 页 354 项商品，出货箱 342 项收购价，新玩家起始 100 币；`/stardew help` 查看全部经济指令。
- **任务书**：131 章 / 1112 个任务，主线 8 章 69 个任务，8 类收集线 123 个小章节；覆盖 157 个模组、9159 件物品、78 个玩法任务，材料奖励 1230 条。
- **ModAtlas 1.0.26**：371 条指南覆盖全部 367 个 JAR。
- 保留此前版本的既有调整：农场闭环模组、老饕 Gourmand 档位 HUD 修复、AppleSkin 原版、关闭 Immersive Cozy 自动隐藏 HUD、Derivative 光影天空与阳光调柔、Immersive Storms 渲染修复与前期汉化；继续不含 Grand Teleport。

## 联机方式

房主直接使用同一份整合包启动游戏，创建世界后通过 Axolotl「多人游戏 → 联机房间」或原版「对局域网开放」让朋友加入。朋友导入同一份 `.mrpack` 后即可连接；所有人必须使用相同的 367 个模组与配置，不能单独删改模组。

- 这是客户端整合包，不能直接当作独立专用服务端运行；若要开独立服务器，需要另行裁剪 `environment=client` 模组。
- 包内不包含 `saves/`；房主新建世界即可。
- 静态校验已通过：367 个模组 JAR 与房主实例集合一致；未启动游戏做实际联机测试。

## 包内内容

- 367 个模组（93 个仅客户端，274 个通用）
- 完整 `config/`（任务书 131 章 / 1112 个任务、星露谷经济商店与收购价、Beginner's Delight、Order Up!、Iris 光影配置、FancyMenu、Titlescape 等）
- `options.txt`（完整按键配置）
- `resourcepacks/` 与 `shaderpacks/`
- `data/serilum/`、`bivrik/`、`oneconfig/`

## 文档

- [朋友安装与联机说明](朋友安装与联机说明.md)
- [分发包校验信息](分发包校验信息.txt)
- [GitHub Release](https://github.com/null1210/yu-ni-chang-xiang-shou/releases/tag/v1.1.4)
