# 与你长相守整合包

Minecraft **26.3** / Fabric Loader **0.20.1** 联机客户端整合包，369 个模组，包含完整游戏配置、按键配置、资源包与光影，不含地图存档。

## 直接下载

### [YuNiChangXiangShou-26.3-Fabric-v1.0.0.mrpack](https://github.com/null1210/yu-ni-chang-xiang-shou/releases/download/v1.0.0/YuNiChangXiangShou-26.3-Fabric-v1.0.0.mrpack)

- 文件大小：813494410 字节（775.81 MiB）
- SHA-256：`7fc27f41ce712ad64f41f80209f40b128dc7096d628c77ae918010a4591cacff`

> 下载链接指向 GitHub Release 的 `.mrpack` 文件；把下载的文件拖进 Axolotl 即可导入为实例。

## 联机方式

房主直接使用同一份整合包启动游戏，创建世界后通过 Axolotl「多人游戏 → 联机房间」或原版「对局域网开放」让朋友加入。朋友导入同一份 `.mrpack` 后即可连接；所有人必须使用相同的 369 个模组与配置，不能单独删改模组。

- 这是客户端整合包，不能直接当作独立专用服务端运行；若要开独立服务器，需要另行裁剪 `environment=client` 模组。
- 包内不包含 `saves/`；房主新建世界即可。
- 静态校验已通过：369 个模组 JAR 与房主实例逐个 SHA-256 一致；未启动游戏做实际联机测试。

## 包内内容

- 369 个模组（97 个仅客户端，272 个通用）
- 完整 `config/`（任务书、Beginner's Delight 配置、Order Up!、Iris 光影配置、FancyMenu、Titlescape 等）
- `options.txt`（256 条按键配置）
- `resourcepacks/`（24 个文件）与 `shaderpacks/`（含 `Derivative Main d24.4.4.zip` 等）
- `data/serilum/`、`bivrik/`、`oneconfig/`

## 文档

- [朋友安装与联机说明](朋友安装与联机说明.md)
- [分发包校验信息](分发包校验信息.txt)
- [GitHub Release](https://github.com/null1210/yu-ni-chang-xiang-shou/releases/tag/v1.0.0)
