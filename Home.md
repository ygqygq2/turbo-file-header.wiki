# turbo-file-header 扩展介绍

[![Visual Studio Marketplace Version](https://img.shields.io/visual-studio-marketplace/v/ygqygq2.turbo-file-header.svg?color=07c160&label=turbo-file-header&logo=visual-studio-code)](https://marketplace.visualstudio.com/items?itemName=ygqygq2.turbo-file-header)
![Visual Studio Marketplace Installs](https://img.shields.io/visual-studio-marketplace/i/ygqygq2.turbo-file-header)

[English](https://github.com/ygqygq2/turbo-file-header/blob/main/README.md)

Turbo file header, 可以全局设置文件头或者项目级设置文件头。

## 功能介绍

- `ctrl + alt + h` 快捷键生成/更新文件头。
- `ctrl + alt + /` 快捷键添加函数注释，当光标在函数名行时。
- 支持全局配置文件头模板。
- 项目中生成自定义 yaml 格式文件头配置文件，易配置，其它人只要安装扩展可直接使用，更符合统一协作开发。
- 更友好的注释高亮显示，支持自定义配置。
- 支持各种语言[VSCode known identifiers](https://code.visualstudio.com/docs/languages/identifiers#_known-language-identifiers).
- 扩展配置说明多语言显示 l10n 支持.

## 如何安装

1. 从 vscode 扩展商店查找 `turbo-file-header`，官方作者 `ygqygq2`；
2. 直接访问链接 [turbo-file-header](https://marketplace.visualstudio.com/items?itemName=ygqygq2.turbo-file-header)，然后点击 “Install”；
3. 离线安装，[下载地址](https://github.com/ygqygq2/turbo-file-header/releases/latest)，然后在 vscode 中使用命令或者直接拖拽安装，点击侧边栏的扩展图标（形状像四个小方块的图标）打开扩展视图，
将 .vsix 文件直接拖拽到扩展视图中；
4. 命令安装， `code --install-extension ygqygq2.turbo-file-header` 或者 `code --install-extension <turbo-file-header.vsix 路径>`

## 如何使用

1. 打开一个文件，使用快捷键 `ctrl + alt + h` 生成/更新文件头；
2. 使用命令 `Turbo File Header: Generate Custom Template Config File` 生成项目级自定义文件头配置文件；
3. 使用命令 `Turbo File Header: Batch Update File Header` 批量更新文件头；

## Q&A

查看[问题参考](https://github.com/ygqygq2/turbo-file-header/wiki/Q&A)
