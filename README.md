# Anthropic Fonts

[![TTF 静态实例 35 个](https://img.shields.io/badge/TTF-35%20static-F7D9C4?style=flat-square)](ttf/) [![WOFF2 可变文件 5 个](https://img.shields.io/badge/WOFF2-5%20variable-CDE7D8?style=flat-square)](woff2-original/) ![字重轴 300 到 800](https://img.shields.io/badge/wght-300%20to%20800-E6D7F2?style=flat-square) ![仅限个人使用](https://img.shields.io/badge/use-personal%20only-F6D6E0?style=flat-square) ![权利归 Anthropic](https://img.shields.io/badge/rights-Anthropic-DCE7F7?style=flat-square) [![复刻自 matthieuhuguet/anthropic-fonts](https://img.shields.io/badge/fork-matthieuhuguet%2Fanthropic%20fonts-EDEDED?style=flat-square)](https://github.com/matthieuhuguet/anthropic-fonts) [![stars](https://img.shields.io/github/stars/Euphrosina/anthropic-fonts?style=flat-square&label=stars&color=F6D6E0)](https://github.com/Euphrosina/anthropic-fonts/stargazers)

简体中文为主文档，[English version](README.en.md) 在隔壁小房间。

> 这是一间安安静静的小仓库。几份 Anthropic 字体的复刻备份排好队待着，不吵不闹，等需要的人来牵走。它是从 [matthieuhuguet/anthropic-fonts](https://github.com/matthieuhuguet/anthropic-fonts) 复刻来的小副本，不是官方发布哦。
>
> **小声且认真地补充**：字体不是我画的，权利归 Anthropic 所有。本仓库只是个人备份与学习把玩，没有 LICENSE 文件，也不授予任何额外权利。请把它们留在自己的机器和小项目里，别拿去商用，别塞进对外产品，好吗。

**翻一翻**：[这里住着谁](#这里住着谁) · [目录里有什么](#目录里有什么) · [抱回家](#抱回家) · [怎么用](#怎么用) · [使用前的三件小事](#使用前的三件小事) · [归属与下架](#归属与下架) · [小档案](#小档案)

## 这里住着谁

三大家族，字重从 300 到 800 共七档，像七级小台阶，慢慢踩上去就好：Light、Regular、Medium、SemiBold、Bold、ExtraBold、Black。

| 家族 | 风格 | 覆盖范围 |
| --- | --- | --- |
| `AnthropicSans` | 无衬线 | 罗马体 + 斜体，各七档 |
| `AnthropicSerif` | 衬线 | 罗马体 + 斜体，各七档 |
| `AnthropicMono` | 等宽 | 罗马体，七档 |

## 目录里有什么

| 路径 | 里面是什么 | 数量 |
| --- | --- | --- |
| `ttf/` | 从原始可变字体导出的静态 TTF 实例 | 35 个 |
| `woff2-original/` | Anthropic 原样发布的可变 WOFF2，带 `wght` 轴 | 5 个 |

<details>
<summary>把文件名摊开看看（点一下才展开，它有点怕生）</summary>

`ttf/` 按 `家族-字重[Italic].ttf` 排队：

```text
AnthropicMono-Black.ttf
AnthropicMono-Bold.ttf
AnthropicMono-ExtraBold.ttf
AnthropicMono-Light.ttf
AnthropicMono-Medium.ttf
AnthropicMono-Regular.ttf
AnthropicMono-SemiBold.ttf
AnthropicSans-Black.ttf
AnthropicSans-BlackItalic.ttf
AnthropicSans-Bold.ttf
AnthropicSans-BoldItalic.ttf
AnthropicSans-ExtraBold.ttf
AnthropicSans-ExtraBoldItalic.ttf
AnthropicSans-Italic.ttf
AnthropicSans-Light.ttf
AnthropicSans-LightItalic.ttf
AnthropicSans-Medium.ttf
AnthropicSans-MediumItalic.ttf
AnthropicSans-Regular.ttf
AnthropicSans-SemiBold.ttf
AnthropicSans-SemiBoldItalic.ttf
AnthropicSerif-Black.ttf
AnthropicSerif-BlackItalic.ttf
AnthropicSerif-Bold.ttf
AnthropicSerif-BoldItalic.ttf
AnthropicSerif-ExtraBold.ttf
AnthropicSerif-ExtraBoldItalic.ttf
AnthropicSerif-Italic.ttf
AnthropicSerif-Light.ttf
AnthropicSerif-LightItalic.ttf
AnthropicSerif-Medium.ttf
AnthropicSerif-MediumItalic.ttf
AnthropicSerif-Regular.ttf
AnthropicSerif-SemiBold.ttf
AnthropicSerif-SemiBoldItalic.ttf
```

`woff2-original/` 只有五只，都是带字重轴的可变字体：

```text
AnthropicMono.woff2
AnthropicSans-Italics.woff2
AnthropicSans-Romans.woff2
AnthropicSerif-Italics.woff2
AnthropicSerif-Romans.woff2
```

</details>

## 抱回家

```bash
git clone https://github.com/Euphrosina/anthropic-fonts.git
```

clone 完就是全部啦。它不构建、不发版、不跑 CI，安安静静待着。

## 怎么用

网页里用可变 WOFF2 最省事，两段 `@font-face` 就够乖了：

```css
@font-face {
  font-family: 'AnthropicSans';
  src: url('./woff2-original/AnthropicSans-Romans.woff2') format('woff2');
  font-weight: 300 800;
  font-style: normal;
}

@font-face {
  font-family: 'AnthropicSans';
  src: url('./woff2-original/AnthropicSans-Italics.woff2') format('woff2');
  font-weight: 300 800;
  font-style: italic;
}
```

想在本机排版，就到 `ttf/` 里挑对应字重双击安装；斜体文件名带 `Italic`，罗马体不带，认起来不难的。

## 使用前的三件小事

- [ ] 我只在本机或自己的小项目里用它
- [ ] 我不会把它商用、分发或塞进对外产品
- [ ] 我记得字体是 Anthropic 的，不是我的

## 归属与下架

- 上游副本：[matthieuhuguet/anthropic-fonts](https://github.com/matthieuhuguet/anthropic-fonts)
- 字体权利归 Anthropic 所有；本仓库没有 LICENSE 文件，也不代签任何授权
- 如果 Anthropic 的朋友路过，希望它下架，招呼一声就好，它会乖乖收拾干净
- 原上游那句 "If you are from Anthropic and want this removed, just reach out." 的意思，原样留在这里

## 小档案

| 项 | 值 |
| --- | --- |
| 仓库性质 | fork，个人归档，非官方发布 |
| Releases | 暂无，它不爱热闹 |
| CI 与构建 | 暂无，安安静静 |
| 许可证文件 | 暂无，不假装拥有 |
| 默认语言 | 简体中文（[English](README.en.md) 在隔壁） |

---

字体归 Anthropic。这里只是一份排好队、不吵闹的复刻备份。[English version](README.en.md)
