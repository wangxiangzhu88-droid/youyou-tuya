# 悠悠图鸭

悠悠图鸭是一款在 Mac 本地运行的图片压缩工具。把图片拖进窗口即可处理，也可以通过 Finder 右键菜单操作。支持批量处理、压缩前后对比和历史记录。

**[下载悠悠图鸭 1.46（DMG）](https://github.com/wangxiangzhu88-droid/youyou-tuya/releases/download/v1.46/YouyouTuya-1.46-macOS-arm64.dmg)**

## 安装与初次使用

适用于 Apple 芯片 Mac（M 系列），系统要求 macOS 13 或以上。

1. 双击下载的 DMG，将「悠悠图鸭」拖到 Applications 文件夹。
2. 从「应用程序」打开「悠悠图鸭」。本版使用本地签名。若 macOS 拦截首次启动，请确认下载来源后查看「系统设置 → 隐私与安全性」提供的打开选项。
3. 首次使用可以先拖入一张图片的副本，查看压缩后的大小和画质，再批量处理。

## 从 1.45 升级

**1.45 用户只需手动升级这一次。** 等正在处理的图片完成后，退出悠悠图鸭，下载上方的 1.46 安装包。双击 DMG，把「悠悠图鸭」拖到原安装位置，在 Finder 提示时选择「替换」，再从 Dock 或「应用程序」打开。

从 1.46 起，打开 App 会在后台检查 GitHub 最新稳定版。发现新版后会自动下载、校验，并在空闲时原位更新、重新打开。正在压缩、恢复或有待处理图片时会保留当前工作。请从有写入权限的应用程序文件夹启动，磁盘映像内的副本不会自动更新。

## 第三方组件

应用使用 pngquant、libimagequant、oxipng、libjpeg-turbo、Gifsicle 和 libwebp。相关许可、署名及部分组件的对应源码随应用放在 Contents/Resources/Licenses 下。libwebp 和 libsharpyuv 的许可见[随发布提供的 WebP 许可文件](WebP-LICENSE.txt)。
