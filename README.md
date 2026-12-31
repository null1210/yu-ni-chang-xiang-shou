# 与你长相守整合包

Minecraft **26.3** / Fabric Loader **0.20.1** 联机客户端整合包，**368 个模组**，包含完整游戏配置、按键配置、资源包与光影，不含地图存档。

## 直接下载（v1.0.3）

### [YuNiChangXiangShou-26.3-Fabric-v1.0.3.mrpack](https://github.com/null1210/yu-ni-chang-xiang-shou/releases/download/v1.0.3/YuNiChangXiangShou-26.3-Fabric-v1.0.3.mrpack)

- 文件大小：812435444 字节（774.80 MiB）
- SHA-256：`2ed281ec5e08e27b6c31b25cf75dd969fc2921f2715516e80cf465398aeace20`

> 下载链接指向 GitHub Release 的 `.mrpack` 文件；把下载的文件拖进 Axolotl 即可导入为实例。

## v1.0.3 变更

- **修复进世界渲染崩溃**：Immersive Storms 的 Subtle Effects 兼容层仍引用旧包名，已改为新版 `einstein.subtle_effects.util`，解决 `NoClassDefFoundError`。
- 其余内容与 v1.0.2 一致：11 个命名空间 1641 条汉化、DragonForge 中文化与 Dochi 小游戏牌桌中文游戏名。
- 模组保持 **368** 个（97 个仅客户端，271 个通用）；仍不含 Grand Teleport；任务书与 256 条按键配置保留。

## 联机方式

房主直接使用同一份整合包启动游戏，创建世界后通过 Axolotl「多人游戏 → 联机房间」或原版「对局域网开放」让朋友加入。朋友导入同一份 `.mrpack` 后即可连接；所有人必须使用相同的 368 个模组与配置，不能单独删改模组。

- 这是客户端整合包，不能直接当作独立专用服务端运行；若要开独立服务器，需要另行裁剪 `environment=client` 模组。
- 包内不包含 `saves/`；房主新建世界即可。
- 静态校验已通过：368 个模组 JAR 与房主实例集合一致，不包含 `grand-teleport-26.3-build252.jar`；未启动游戏做实际联机测试。

## 包内内容

- 368 个模组（97 个仅客户端，271 个通用）
- 完整 `config/`（任务书、Beginner's Delight、Dochi 小游戏配置、Order Up!、Iris 光影配置、FancyMenu、Titlescape 等）
- `options.txt`（256 条按键配置）
- `resourcepacks/` 与 `shaderpacks/`（含 `Derivative Main d24.4.4.zip` 等）
- `data/serilum/`、`bivrik/`、`oneconfig/`

## 文档

- [朋友安装与联机说明](朋友安装与联机说明.md)
- [分发包校验信息](分发包校验信息.txt)
- [GitHub Release](https://github.com/null1210/yu-ni-chang-xiang-shou/releases/tag/v1.0.3)
