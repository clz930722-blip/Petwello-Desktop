# ZeroSeven 实录核对卡 · A field guide to four Windows clips

**怎么判断猫真的换了位置？** 先找一个没动的物体，再看猫脚下。只看尾巴，容易把原地摆动当成走路。遇到切镜，换一个参照点再量。

**Did the cat actually move across the screen?** Pick a fixed landmark and watch the paws. If the camera cuts, start a fresh comparison.

## 四个观察点 · Four things to look for

下表取自 2026 年 12 月 7 日公开的早期 Windows 实录。具体构建号未知。四段原片均为 1280 × 720、24 fps，帧号从 0 开始。时间约等于帧号除以 24。

These early Windows clips were published on Dec 7, 2026. The exact build is unknown. For these 1280 × 720 recordings at 24 fps, divide the zero-based frame number by 24 to get the time in seconds.

| 原片 · Clip | 总帧数 · Frames | 对照帧 · Compare | 观察方法 · Where to look |
| --- | ---: | --- | --- |
| [控制盘 · Controls](https://www.petwello.top/desktop-custom/zeroseven-classics/ZeroSeven-01-dial.mp4) | 218 | 119 → 171 | 右下角小圆钮保持原位，猫向左走。The small button stays put as the cat moves left. |
| [玩耍 · Play](https://www.petwello.top/desktop-custom/zeroseven-classics/ZeroSeven-03-playtime.mp4) | 334 | 179 → 180 | 蓝色窗格也变小了。这里切到全景，跨镜头的距离不可直接相减。The blue panes shrink too. Reset your ruler at this cut. |
| [叫停 · Stop](https://www.petwello.top/desktop-custom/zeroseven-classics/ZeroSeven-05-response.mp4) | 211 | 132 → 168 | 比较落脚处和尾尖，分开看收步与摆尾。Compare the paws and the tail tip separately as the cat settles. |
| [窗沿 · Window](https://www.petwello.top/desktop-custom/zeroseven-classics/ZeroSeven-07-window.mp4) | 551 | 420 → 479 → 510 | 记事本上沿、低身落地、重新站稳。Follow the cat from the Notepad title bar through the crouch to standing. |

录屏能展示动作顺序。若要测量输入延迟，还需要同一时钟下的输入记录。A video shows the sequence. Measuring input latency also requires a timestamped input event on the same clock.

## 本地核对 · Check a saved original

用 PowerShell 在原片目录核对文件。下面这行只读取 MP4。社交平台可能转码，帧号和摘要都可能变化。

Run this read-only command in the folder containing the original MP4. Social platforms can re-encode videos and change both the frame count and the file digest.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\ZeroSeven-07-window.mp4'
```

| 原片文件名 · Original | SHA-256 |
| --- | --- |
| `ZeroSeven-01-dial.mp4` | `9b711f84a2808315fda2b602cb3af2b57436cb38a4a0e0349e860dae40db92e8` |
| `ZeroSeven-03-playtime.mp4` | `494ea5a288b2403030cb314d45d194c63fbc1951ed418c254ff87d1fc6f2bd9a` |
| `ZeroSeven-05-response.mp4` | `50b5a80a48dbf4f5401cf52c14be7757fb563c1d54ac1c358de3f94d95336873` |
| `ZeroSeven-07-window.mp4` | `9020af07b8393e66fa9e46d51e386c3a8c0cbc83763f39e9954d28fb208186a6` |

**以上摘要只适用于视频。** Windows x64 公测程序 0.3.124.10 未签名。安装前请核对官方安装文件的 SHA-256，来源不明、校验不符或系统阻止时请停止。安装程序后，从「加宠」导入原样保留的 ZeroSeven 0.3.0 宠物包。

**These hashes cover the videos only.** The Windows x64 beta (0.3.124.10) is unsigned. Check the official installer package hash. Stop if the source is unclear, the hash differs or Windows blocks it. Install the app, then import the intact ZeroSeven 0.3.0 pet pack via **加宠**.

[Windows 安装与校验指南 · Setup and verification](./WINDOW-WALK.md)

你忙你的，你的它陪在桌面。

*探窗 Petwello 团队自有产品实录 · AI 辅助编辑 · Petwello team recordings with AI-assisted editing*
