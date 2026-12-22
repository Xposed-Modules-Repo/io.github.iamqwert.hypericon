# HyperIconRefresh

修复 HyperOS 4 在切换桌面壁纸或系统主题后，桌面主题图标（Themed Icons）不刷新的问题。采用与系统深色模式一致的“息屏后无感刷新”策略，不打断当前亮屏操作。

## 功能

- 切换壁纸：绕过 HyperOS 对壁纸来源的拦截，让 Monet 取色立即重算。
- 切换深浅色：检测桌面配置变化，息屏后清理桌面图标缓存并重启桌面，下次亮屏时图标刷新。

## 要求

- HyperOS 4 / Android 16+
- libxposed API 102 框架
- 模块作用域：`com.android.systemui` 与 `system`

## 安装

1. 安装模块 APK。
2. 在 LSPosed 中启用模块，作用域勾选“系统界面”（`com.android.systemui`）与“系统框架”（`system`）。
3. 重启设备后生效；由于作用域包含系统框架，更新模块也需重启。
4. 切换壁纸或系统深浅色后，息屏再亮屏即可看到图标更新。

## 局限

受桌面图标缓存机制限制，本模块无法做到即时、无缝、不打断的图标切换：

- 切换壁纸或主题时不会立即刷新图标，需息屏后由模块清除桌面缓存并停止桌面，亮屏后桌面冷启动重建缓存时才生效。
- 所有即时切换方案，无一例外要求桌面立刻重载。
- 这是息屏后的延迟更新方案，不适用于要求实时同步或零打断的场景。

## 源码与反馈

- 源码：https://github.com/iamqwert/HyperIconRefresh
- English README：https://github.com/iamqwert/HyperIconRefresh/blob/main/README_EN.md
- 问题反馈：https://github.com/iamqwert/HyperIconRefresh/issues

## 许可

GPL-3.0
