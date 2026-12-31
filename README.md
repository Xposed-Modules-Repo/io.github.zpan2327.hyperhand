# HyperHand

为 **HyperOS 3 / 4** 打造的系统增强模块：**单手模式增强、桌面快捷菜单滑选、音量键映射**。
只改触发与交互层，不改系统文件、不替换 APK，停用模块即恢复原状。


## 动图演示

实机演示，黑点为手指触点：

| 单手模式增强 | 快捷菜单滑选 |
|---|---|
| ![单手模式增强](screenshots/onehand-demo.gif) | ![快捷菜单滑选](screenshots/slide-demo.gif) |

## 功能

- **单手模式增强**：放大底部触发区并开放自定义（默认延伸至 Dock 上沿）；自然 / 灵敏 / 防误触三档；
  快甩与慢拉双路径判定；模糊壁纸背景；在模糊区下滑可直接拉出通知 / 控制中心并自动退出；
  缩小与恢复动画的时长、曲线可调；不与页面滚动冲突。
- **快捷菜单滑选**：桌面长按图标弹出菜单后不松手，直接滑到目标菜单项、抬手即选中；
  菜单在上方或下方都可用，图标不动，命中项有按压态与系统同款震动。
- **音量键映射**：把音量上 / 下键的短按、长按、双击、连按映射为下一首、上一首、播放 / 暂停、音量加 / 减等动作；
  可按前台应用、播放状态、锁屏、充电等条件生效，支持生效时间段（全天 / 仅白天 / 仅夜晚 / 自定义，昼夜按当地日出日落判断），
  优先级分高 / 中 / 低三档；规则与编辑页均为 Miuix OS4 玻璃组件，支持长按复制 / 编辑 / 删除。
- **其他**：四条件激活检测（HyperOS 3 / 4 + libxposed API 102 + 模块已启用 + 三个作用域全部勾选生效）；
  浅色 / 深色 / 流光溢彩 / 极黑模式；两种悬浮底栏；日志导出与清除；简体中文 / 繁體中文 / English。

## 截图

| 概览 | 单手模式增强 · 快捷菜单滑选 | 音量键映射 |
|---|---|---|
| ![概览](screenshots/overview-light.png) | ![单手模式与滑选设置](screenshots/slide-light.png) | ![新建按键映射规则](screenshots/keymap-light.png) |



## 支持环境

| 项目 | 要求 |
|---|---|
| 系统 | **HyperOS 3 / 4**（Android 16 / 17）；其他系统显示红色「不支持的系统」 |
| 框架 | 支持 **libxposed API 102** 的框架（Vector 2.x / 新版 LSPosed）；LSPosed 1.9.x（API 101）不可用 |
| 作用域 | 需全部勾选：`system`（按键映射）、`com.android.systemui`（单手模式）、`com.miui.home`（桌面滑选） |
| Root | 日常使用不需要；「重启作用域」与读取 LSPosed 配置需要 Root 授权 |
| 测试环境 | Xiaomi 14（23127PN0CC）· HyperOS 4 `4.0.2.0.XNCCNXM.D02`（Android 17）· 系统桌面 `RELEASE-8.01.03.343-261102-12071722-R`；另在 HyperOS 3 `OS3.0.305.0.WNCCNXM`（Android 16）验证 |

> 其他小米 / 红米机型理论上可用，但系统类名或方法名不同会让钩子静默失效（不会崩溃），请自行测试；折叠屏与平板未验证。

## 安装

1. 下载 APK 安装，在 Vector / LSPosed 中启用 **HyperHand**，并勾选全部三个作用域：
   `system`、`com.android.systemui`、`com.miui.home`。
2. 重启系统框架 / 系统界面 / 桌面（或重启手机）。
3. 打开 App，看到绿色「模块已激活」即可使用；升级后可在概览页右上角菜单点「全部重启」。

## 引用

界面与实现参考：[Miuix](https://github.com/compose-miuix-ui/miuix) ·
[AndroidLiquidGlass](https://github.com/Kyant0/AndroidLiquidGlass) ·
[LiquidDemo](https://github.com/zPan2327/LiquidDemo) ·
[KernelSU](https://github.com/tiann/KernelSU) ·
[SonyPods](https://github.com/Mercury000/SonyPods) ·
[libxposed API](https://github.com/libxposed/api)

## 源码与文档

源码：<https://github.com/zPan2327/HyperHand> ·
使用说明：[docs/USAGE.md](https://github.com/zPan2327/HyperHand/blob/main/docs/USAGE.md) ·
更新记录：[CHANGELOG.md](https://github.com/zPan2327/HyperHand/blob/main/CHANGELOG.md)

## License

[MIT](https://github.com/zPan2327/HyperHand/blob/main/LICENSE)
