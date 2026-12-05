# 随包字体（`Fonts/`）

所有 TTF 与许可文本均在本目录，无子文件夹。

## HarmonyOS

许可 [`LICENSE_Fonts.txt`](LICENSE_Fonts.txt)（HarmonyOS Sans Fonts License）。分发时须在明显位置声明使用 HarmonyOS Sans 字体族。

| 文件 | 类型 | 用途 |
|------|------|------|
| `HarmonyOS_Sans_SC.ttf` | 可变 `wght` 40–900 | 简体 UI、CJK 回退（替代原 Inter + Noto Sans SC） |
| `HMSymbolVF.ttf` | 可变 `wght` | HarmonyOS 图标符号（PUA `U+F0000` 起） |
| `HMOSColorEmojiCompat.ttf` | CBDT 彩色位图 | 内联 emoji 主体 |
| `HMOSColorEmojiFlags.ttf` | CBDT 彩色位图 | 内联国旗 emoji（与 Compat 成对注册） |

## Noto / Twemoji 回退

| 文件 | 作用 | 许可 |
|------|------|------|
| `NotoColorEmoji-Regular.ttf` | 彩色 emoji | [`OFL_NotoEmoji.txt`](OFL_NotoEmoji.txt) |
| `NotoEmoji-Regular.ttf` | 单色 emoji 轮廓 | `OFL_NotoEmoji.txt` |
| `Twemoji.Mozilla.ttf` | 彩色 emoji（备用） | [`LICENSE_Emoji.txt`](LICENSE_Emoji.txt) |

## 校验

同级 `ez2lazer-resources` 时：`dotnet test osu.Game.Tests --filter FullyQualifiedName~EzHarmonyBundledFontProbeTest`