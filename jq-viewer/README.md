# JQ Viewer · 跳格

[JQ Viewer #13](https://github.com/JUKOMU/JQ-Viewer/issues/13) · [MIT](LICENSE) · Independent proposal

把一页漫画的三格分镜收进对话气泡，右下角留出字母 Q 的尾巴。斜向的间隙分隔画面，橙色的一格标记当前阅读位置。橙色 `#E8843C` 和纸白 `#FFFAF6` 取自项目的[界面色值](https://github.com/JUKOMU/JQ-Viewer/blob/HEAD/src/theme/jq-colors.css)，配深梅色 `#322333`。

![圆角方形、圆形裁切、单色和 16 到 96 像素的预览](preview.png)

| 用途 | 文件 | 说明 |
| --- | --- | --- |
| 通用 | [SVG](app.svg) · [1024 PNG](app.png) | 方形满版底图 |
| 桌面 | [SVG](desktop.svg) · [ICO](desktop.ico) · [256 PNG](desktop-256.png) | 透明圆角。ICO 内含 16、32、64 和 256 像素的 PNG |
| Android | [前景 SVG](foreground.svg) · [432 PNG](foreground-432.png) · [主题图层](themed.svg) | 背景用纯色 `#322333`，前景已包含安全留白。导入时保留整个画布 |
| 单色 | [SVG](mono.svg) | 可独立用于浅色底 |

在 432 像素的前景画布上，所有非透明像素中心距画布中心不超过 129 像素，落在直径 264 像素的安全圆内。已逐尺寸解码 ICO，核对与桌面 PNG 一致。预览是设计对照，尚未在设备上安装。图形由几何路径绘制，使用了 AI 辅助，无第三方图案或嵌入字体。
