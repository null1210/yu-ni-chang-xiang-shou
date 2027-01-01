# 与你长相守整合包

Minecraft **26.3** / Fabric Loader **0.20.1** 联机客户端整合包，**365 个模组**，包含完整游戏配置、按键配置、资源包与光影，不含地图存档。

## 直接下载（v1.0.9）

### [YuNiChangXiangShou-26.3-Fabric-v1.0.9.mrpack](https://github.com/null1210/yu-ni-chang-xiang-shou/releases/download/v1.0.9/YuNiChangXiangShou-26.3-Fabric-v1.0.9.mrpack)

- 文件大小：814650300 字节（776.91 MiB）
- SHA-256：`2cff57eda35bb10f722b5a5a053e738a058d4ea5f0bd98712a67c2d6192e93c8`

> 下载链接指向 GitHub Release 的 `.mrpack` 文件；把下载的文件拖进 Axolotl 即可导入为实例。

## v1.0.9 变更

- **按农场经营闭环改造整合包**：删除 Dochi 小游戏、ArcadeGift、Blockverse，并清理 15 个重叠或冗余模组；Balm 更新到 26.3.0.4，模组总数 365 个（93 个仅客户端、272 个通用）。
- **新增 15 个模组**：Tom's Simple Storage、Farming for Blockheads、Serene Seasons、SeasonHud、Forge Config API Port、Brewin' And Chewin'、Brewing Tea Tales、Stardew Fishing、Teleport Player Assist、Nature's Compass、Explorer's Compass、Trinkets Updated、Nameless Trinkets、Macaw's Furniture、Inventory Profiles Next（含 libIPN）。
- **任务书重建**：129 章 / 1110 个任务；主线 8 章 69 个任务，新增「农场与出货」「探索与补给」；8 类 121 个收集小章节，共 9156 件物品；收集线改为完成对应主线节点后解锁。
- **ModAtlas 更新到 1.0.25**：369 条指南覆盖全部 365 个 JAR。
- 保留此前修复：老饕 Gourmand x2/x3 档位 HUD 同步、AppleSkin 原版、Immersive Cozy 自动隐藏 HUD 关闭、Derivative 光影天空/阳光调柔、Immersive Storms 渲染崩溃修复与前期汉化；继续不含 Grand Teleport。

## 联机方式

房主直接使用同一份整合包启动游戏，创建世界后通过 Axolotl「多人游戏 → 联机房间」或原版「对局域网开放」让朋友加入。朋友导入同一份 `.mrpack` 后即可连接；所有人必须使用相同的 365 个模组与配置，不能单独删改模组。

- 这是客户端整合包，不能直接当作独立专用服务端运行；若要开独立服务器，需要另行裁剪 `environment=client` 模组。
- 包内不包含 `saves/`；房主新建世界即可。
- 静态校验已通过：365 个模组 JAR 与房主实例集合一致，不含小游戏与被清理的旧模组；未启动游戏做实际联机测试。

## 包内内容

- 365 个模组（93 个仅客户端，272 个通用）
- 完整 `config/`（任务书 129 章 / 1110 个任务、Beginner's Delight、Order Up!、Iris 光影配置、FancyMenu、Titlescape 等）
- `options.txt`（完整按键配置）
- `resourcepacks/` 与 `shaderpacks/`（含 `Derivative Main d24.4.4.zip` 等）
- `data/serilum/`、`bivrik/`、`oneconfig/`

## 文档

- [朋友安装与联机说明](朋友安装与联机说明.md)
- [分发包校验信息](分发包校验信息.txt)
- [GitHub Release](https://github.com/null1210/yu-ni-chang-xiang-shou/releases/tag/v1.0.9)
