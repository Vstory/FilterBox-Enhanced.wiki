# FilterBox-Enhanced Wiki

**FilterBox-Enhanced** 是通知滤盒（`com.catchingnow.np`）的 [LSPosed](https://github.com/LSPosed/LSPosed) 增强模块。

它解决的是**列表内容刷新时整行闪烁**的问题：滤盒列表里某条通知的内容或状态一变，那一行就会闪一下。

> 模块**无界面、无开关**，装上启用即生效。

---

## 📚 文档

| 文档 | 内容 |
|---|---|
| [**消除列表闪烁**](消除列表闪烁) | 闪的是什么、模块怎么让它不闪、哪些动画被保留、作用范围与边界 |
| [**安装与作用域**](安装与作用域) | 安装步骤、静态作用域（为何不用手动勾选）、热重载、更新与卸载 |
| [**常见问题**](常见问题) | 装了没效果怎么排查、会不会关掉所有列表动画、需不需要重启、与其它模块是否冲突 |

---

## ⚡ 亮点速览

| | 说明 |
|---|---|
| 🔇 | **不再闪** —— 内容刷新的行在原位置静默重绘 |
| 🎞️ | **动画只削一半** —— 新增 / 删除 / 移动条目的动画**全部保留** |
| 🎯 | **只动滤盒自己的列表** —— 滤盒内其它组件内部的列表不受影响 |
| 📌 | **作用域静态声明** —— 启用即生效，无需手动勾选 |
| ♻️ | **支持热重载** —— 更新模块不用重启滤盒 |
| 🧩 | **不绑定滤盒版本** —— 针对列表控件本身的行为，不依赖业务类名 |

---

## 版本基线

模块当前版本 **1.0.0**（versionCode 1），基于 **libxposed API 102**。

构建产物见 [Releases](https://github.com/Vstory/FilterBox-Enhanced/releases)。

## 相关链接

- 本仓库：[Vstory/FilterBox-Enhanced](https://github.com/Vstory/FilterBox-Enhanced)
- 目标应用：通知滤盒 `com.catchingnow.np`
- 框架：[LSPosed](https://github.com/LSPosed/LSPosed)
