# editorconfig-checker for TerraMaster TOS

依照 .editorconfig 规则检查 NAS 项目文件的换行、缩进与空格。上游开发者为 Max Strübing，TOS 包由 Lu Yifei 维护。

## 安装与使用

适用于 TOS 7。下载适合设备架构的 Deb 和 `SHA256SUMS`，核对摘要后在应用中心手动安装。 [TOS 包发布](https://github.com/LuYifei-TOS-CLI/tos-editorconfig-checker/releases)

```sh
editorconfig-checker ./notes.txt
```

在项目中保存 .editorconfig，再运行此命令检查共享文件。

## 来源

安装包使用已校验的官方 Linux 可执行文件，并随包分发上游许可证。 [官方 Release](https://github.com/editorconfig-checker/editorconfig-checker/releases/tag/v4.0.2) · [对应版本源码](https://github.com/editorconfig-checker/editorconfig-checker/tree/v4.0.2)
