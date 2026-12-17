# 复仇者联盟5 · TC 版

[打开视频下载页](https://github.com/pxsix032-sudo/avengers-5-tc/releases/tag/v1.0)

MP4 · 1920 × 1080 · 02:18:43 · 3,155,502,486 字节

## Windows 下载和合并

1. 打开上方下载页，展开 Assets，下载 `restore.cmd` 和 `video.mp4.001` 至 `video.mp4.031`，放进同一个文件夹。保留原文件名。GitHub 自动生成的 Source code 压缩包不含视频。
2. 确保磁盘至少还有 3.2 GB 空间，双击 `restore.cmd`。脚本会按顺序合并分卷，校验完整文件。
3. 看到 Verified 后，打开同目录的 `Avengers-5-TC.mp4`。确认播放正常后即可删除分卷。

如果上次合并中断，请先移走残留的 `Avengers-5-TC.mp4.partial` 再重试。

## 使用 GitHub CLI 批量下载

已登录并能访问本仓库的用户可在空文件夹运行以下命令，一次下载全部附件。

```sh
gh release download v1.0 --repo pxsix032-sudo/avengers-5-tc
```

macOS 或 Linux 可在下载后执行 `cat video.mp4.??? > Avengers-5-TC.mp4`。

原文件 SHA-256 为 `9b5990474cbe38dbbb06c5c4787e76f0d4c34f3851883d9ca1215905c0bd01ef`。
