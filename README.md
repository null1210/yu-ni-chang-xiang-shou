# 与你长相守整合包

Minecraft **26.3** / Fabric Loader **0.20.1** 联机客户端整合包，**367 个模组**，包含完整游戏配置、按键配置、资源包与光影，不含地图存档。

## 直接下载（v1.1.5）

### [YuNiChangXiangShou-26.3-Fabric-v1.1.5.mrpack](https://github.com/null1210/yu-ni-chang-xiang-shou/releases/download/v1.1.5/YuNiChangXiangShou-26.3-Fabric-v1.1.5.mrpack)

- 文件大小：815230999 字节（777.46 MiB）
- SHA-256：`15c65402bfa7f6d544330ca74f9d118a12e46b031fe6a1f8791bcadd3a1198ff`

> 下载链接指向 GitHub Release 的 `.mrpack` 文件；把下载的文件拖进 Axolotl 即可导入为实例。

## v1.1.5 变更

- **启动修复**：修复 `particle_core-0.3.3+fix1+26.2-NOMOVE.jar` 在配置已关闭 LIGHTMAP、MOVE 优化时仍强制转换粒子类型导致的 `ClassCastException`（`GlowParticle cannot be cast to CachedLightPreparer`）。仅从 `particle_core.mixins.json` 的 client 列表移除 `ParticleGroupBrightnessTickMixin`、`ParticleGroupCachedPosMixin`（19 → 18 项），其余条目与原 JAR 逐字节一致。
- **保留前版修复**：`kaleidoscope_compat` 4 条失效配方已移除；地契客户端入口 `com.plume.deed.DeedClient`、地契元数据 `schemaVersion` 与星露谷经济星之币 `Item.Properties.setId` 均已修复。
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
- 静态校验已通过：367 个模组 JAR 与房主实例集合一致；未启动游戏做实际进世界与联机测试。

## 包内内容

- 367 个模组（93 个仅客户端，274 个通用）
- 完整 `config/`（任务书 131 章 / 1112 个任务、星露谷经济商店与收购价、Beginner's Delight、Order Up!、Iris 光影配置、FancyMenu、Titlescape 等）
- `options.txt`（完整按键配置）
- `resourcepacks/` 与 `shaderpacks/`
- `data/serilum/`、`bivrik/`、`oneconfig/`

## 文档

- [朋友安装与联机说明](朋友安装与联机说明.md)
- [分发包校验信息](分发包校验信息.txt)
- [GitHub Release](https://github.com/null1210/yu-ni-chang-xiang-shou/releases/tag/v1.1.5)
