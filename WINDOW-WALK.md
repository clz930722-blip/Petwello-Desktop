# 探窗 Windows 公测｜先装程序，再选一只桌宠

我开着记事本，第一行还没写，ZeroSeven 已经沿着标题栏走了半圈。要是这时关掉窗口，它会去哪儿？

<a href="https://github.com/clz930722-blip/Petwello-Desktop/blob/main/Petwello-Window-Walk.mp4"><img src="Petwello-Window-Walk.jpg" width="270" alt="ZeroSeven 正沿着 Windows 记事本的标题栏往前走。点击查看窗沿短片。"></a>

**[看 17 秒窗沿短片](https://github.com/clz930722-blip/Petwello-Desktop/blob/main/Petwello-Window-Walk.mp4)** · [下载 MP4](https://raw.githubusercontent.com/clz930722-blip/Petwello-Desktop/main/Petwello-Window-Walk.mp4)

短片节选自探窗早期 Windows 桌面实录，按原速裁成竖屏。下面的步骤对应 Windows x64 公测版 **0.3.124.10**。

## 装好只看到程序坞，猫在哪儿？

Windows 版把程序和宠物分开提供。第一次想让这只猫上桌面，需要下载两个文件。程序装一次，之后换兼容的宠物包就不用重装了。

1. **下载程序和猫。** 打开[探窗官网](https://www.petwello.top/desktop-custom/)，选择 Windows x64 安装压缩包，再单独下载 `ZeroSeven-0.3.0.petpack`。也可以到 [GitHub 官方发布页](https://github.com/clz930722-blip/Petwello-Desktop/releases/tag/desktop-beta-20261209-r58-r95) 找这两个文件。
2. **只解压程序的 ZIP。** 如果探窗正在运行，先从系统托盘退出。核对文件后，完整解压 ZIP，打开里面的安装程序，跟随向导安装。保留宠物包的 `.petpack` 后缀，不用解压。
3. **点「加宠」。** 打开探窗，在程序坞里点「加宠」，选刚下载的宠物包。导入后选中 ZeroSeven，就能在桌面看到它。基础陪伴无需登录。

## 下载后怎样核对文件？

本次公测安装程序尚未做 Windows 发布者签名。请先在下载目录打开 PowerShell，运行下面这条只读命令，并与[官网的 SHA-256 校验文件](https://www.petwello.top/desktop-custom/downloads/SHA256SUMS-Windows-0.3.124.10.txt)逐位比对。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\Petwello-Windows-x64-0.3.124.10-Beta.zip'
```

如果摘要不符、来源不明或 Windows 阻止运行，请先停止安装，保留系统保护。

## 还没有看到猫？

先看看宠物库里有没有 ZeroSeven。如果没有，回到「加宠」选择单独下载的宠物包。如果已有这只猫，确认选中了它，并检查桌宠有没有被隐藏。

想让它陪你写点什么？先打开一个空白的记事本，给窗沿留点空间。

*探窗 Petwello 团队 · 桌面小事 01 · 2026 年 12 月 20 日*
