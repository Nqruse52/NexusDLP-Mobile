[日本語](README.md) | [English](README.en.md) | 简体中文

# NexusDLP-Mobile

由 iOS 客户端（`NexusDLP`）和 Windows 常驻服务端（`NexusDLP-Server`）组成的远程媒体下载器。

> 本仓库仅用于发布二进制文件。源代码不公开，请前往 [Releases](https://github.com/Nqruse52/NexusDLP-Mobile/releases) 下载各版本的 `.zip` / `.ipa` 文件。

## 简介

从 iPhone / iPad 发送链接和下载选项到 Windows 电脑，由 PC 上的 `dlp-engine.exe` 完成视频、图片/画廊与音乐的下载和后处理，并将文件传回 iOS 或保存在 PC 上。Windows 服务端采用便携式结构，不依赖任何绝对路径。

## 主要功能

- **支持三种下载模式**
  - **yt-dlp（视频）**: 按画质与格式下载并处理标签与封面
  - **gallery-dl（图片 / 画廊）**: 针对不同站点进行处理、写入元数据，支持按作品打包为无压缩 `.cbz`（单个 CBZ 直接传输，多个结果打包为 ZIP）
  - **ms-dlp（音乐）**: 支持 m4a / mp3 / flac / opus 格式、封面处理、保留正方形封面、音量标准化与自动内嵌歌词
- **Cookie 管理**: 可使用服务端 `cookies/` 目录中按域名命名的 Cookie 文件（主界面支持按任务开关，默认关闭）
- **标题与元数据语言**: 支持设置 `ja`、`en`、`auto` 等语言
- **远程清理 PC 文件**: 已完成任务支持仅删除历史记录，或删除 PC 端文件（移至回收站或永久删除）
- **Windows GUI 与系统托盘**: 可通过界面或托盘菜单查看状态并直接打开 `cookies/` 文件夹

## 发布文件说明

每个版本提供以下文件：

- **`NexusDLP-Mobile-V<版本>.zip`**（iOS + Windows 服务端整合包）
  - `NexusDLP-V<版本>.ipa`
  - `NexusDLP-Server.exe`
  - `config.example.toml`
  - `bin/dlp-engine.exe`
  - `cookies/`（用于存放域名 Cookie 文件）
- **`NexusDLP-V<版本>.ipa`**（iOS 应用单独安装包）

## 安装与配置

### Windows 服务端

1. 从 [Releases](https://github.com/Nqruse52/NexusDLP-Mobile/releases) 下载 `NexusDLP-Mobile-V*.zip` 并解压到任意目录。
2. 将 `config.example.toml` 复制为 `config.toml`，按需修改端口、认证令牌等配置。
3. 将所需的外部工具（`yt-dlp.exe`、`gallery-dl.exe`、`ffmpeg.exe`、`ffprobe.exe`、`exiftool.exe` 等）放入 `bin/` 目录。
4. 启动 `NexusDLP-Server.exe`。

### iOS 客户端

1. `NexusDLP-V*.ipa` 为**未签名**包，请使用 AltStore / SideStore / Sideloadly 等工具自行签名安装。
2. 打开应用设置中的“PC 服务器连接”，填写服务端地址（局域网或 Tailscale 等）与认证信息。

## 注意事项

- iOS `.ipa` 未经签名，无法直接安装。
- Windows 可执行文件未经代码签名，首次运行时 Windows SmartScreen 可能会弹出提示。
- 请遵守相关法律法规及各平台的服务条款，使用风险由使用者自行承担。
