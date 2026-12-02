# 114514OSlite

一个独立的社区开发项目，以 HiSpark Taurus / Hi3516DV300 为主要参考，为基于 OpenHarmony 的轻量设备开发通知中心。首版关注普通通知与实时更新的通知，例如让同一条计时提醒持续更新、完成时结束。目标使用场景包括健康、穿戴和智能家居设备。

## 名称由来

选择 `114514OSlite` 作为公开仓库名，主要是为了尽量降低版权及品牌混淆风险。`114514` 用作本项目的独立标识，`OSlite` 表示面向轻量设备的系统开发。引用或分发第三方代码、文档及素材时，仍须遵守各自的许可并保留所需声明。

## 开发起点

从可烧录的正式发行物反查产品和桌面。2026-12-02 核对的最高正式版本为 OpenHarmony 7.0 Release。Hi3516 的两个目标在源码中都归为小型系统（`small`）。[OpenHarmony 上游组织](https://gitcode.com/openharmony) · [发行清单](https://gitcode.com/openharmony/manifest)

- **优先 Linux。** 发布包 `hispark_taurus_Linux_20260829.tar.gz` 内的 `args.gn` 指向产品 `ipcamera_hispark_taurus_linux` 和内核系列 `linux-5.10`。同版产品配置选入轻量 UI、相机示例桌面和进程间通信组件。[Linux 产品配置](https://github.com/openharmony/vendor_hisilicon/blob/5ac371d5eecca08ce3e55c321f7ea1998a9834b2/hispark_taurus_linux/config.json) · [发布方 SHA-256](https://repo.huaweicloud.com/openharmony/os/7.0-Release/hispark_taurus_Linux_20260829.tar.gz.sha256)
- **其次 LiteOS-A。** 同板另有独立发行包 `hispark_taurus_LiteOS_20260829.tar.gz`，对应产品 `ipcamera_hispark_taurus`。后续用它核对通知接口与界面能否共用。[LiteOS-A 产品配置](https://github.com/openharmony/vendor_hisilicon/blob/5ac371d5eecca08ce3e55c321f7ea1998a9834b2/hispark_taurus/config.json)

第一轮板上验证要核对启动日志和实际运行的桌面，再让一个独立进程发布、更新和撤销同一条通知。宿主机与板端分别记录，便于他人复现。[7.0 发行说明](https://raw.gitcode.com/openharmony/docs/raw/master/zh-cn/release-notes/OpenHarmony-v7.0-release.md) · [发布目录](https://repo.huaweicloud.com/openharmony/os/7.0-Release/) · [3516 烧录文档](https://github.com/openharmony/docs/blob/f0ad1cb3ccba07b0e15e70d33d53c74ed5d1b295/zh-cn/device-dev/quick-start/quickstart-pkg-3516-burn.md) · [桌面构建入口](https://github.com/openharmony/applications_sample_camera/blob/e0ccd1d7670880906ca90f3bf2b90e614e76f03a/launcher/BUILD.gn)

## 协作

总控会话维护仓库、研发基线和分工，汇总各项验证结果。专项会话分别跟进烧录、通知组件和构建环境，也可以直接修订仓库规范。交接时请标明产品、上游提交、涉及的路径，以及结果来自文档、发布物检查还是实机验证。
