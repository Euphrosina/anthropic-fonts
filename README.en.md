# Anthropic Fonts

[![35 static TTF files](https://img.shields.io/badge/TTF-35%20static-F7D9C4?style=flat-square)](ttf/) [![5 variable WOFF2 files](https://img.shields.io/badge/WOFF2-5%20variable-CDE7D8?style=flat-square)](woff2-original/) ![wght axis 300 to 800](https://img.shields.io/badge/wght-300%20to%20800-E6D7F2?style=flat-square) ![personal use only](https://img.shields.io/badge/use-personal%20only-F6D6E0?style=flat-square) ![rights belong to Anthropic](https://img.shields.io/badge/rights-Anthropic-DCE7F7?style=flat-square) [![forked from matthieuhuguet/anthropic-fonts](https://img.shields.io/badge/fork-matthieuhuguet%2Fanthropic%20fonts-EDEDED?style=flat-square)](https://github.com/matthieuhuguet/anthropic-fonts) [![stars](https://img.shields.io/github/stars/Euphrosina/anthropic-fonts?style=flat-square&label=stars&color=F6D6E0)](https://github.com/Euphrosina/anthropic-fonts/stargazers)

English lives here as a companion. The [简体中文主文档](README.md) is the default one.

> This is a very quiet little repo. A few copies of the Anthropic fonts sit here in neat rows, making no fuss at all, waiting patiently for someone to take them home. It is a small fork of [matthieuhuguet/anthropic-fonts](https://github.com/matthieuhuguet/anthropic-fonts), not an official release.
>
> **A small but serious note**: I did not draw these fonts. The rights belong to Anthropic. This repo is only a personal backup for learning and tinkering; there is no LICENSE file here, and it grants no extra rights. Please keep the fonts on your own machine and in your own little projects, do not use them commercially, and do not slip them into a shipped product. Thank you kindly.

**Peek around**: [Who lives here](#who-lives-here) · [What is in the folders](#what-is-in-the-folders) · [Take it home](#take-it-home) · [How to use](#how-to-use) · [Three tiny promises](#three-tiny-promises) · [Credit and takedown](#credit-and-takedown) · [Little ledger](#little-ledger)

## Who lives here

Three families, seven weights from 300 to 800, like seven small steps to climb slowly: Light, Regular, Medium, SemiBold, Bold, ExtraBold, Black.

| Family | Style | Coverage |
| --- | --- | --- |
| `AnthropicSans` | Sans | Romans + Italics, seven weights each |
| `AnthropicSerif` | Serif | Romans + Italics, seven weights each |
| `AnthropicMono` | Mono | Romans, seven weights |

## What is in the folders

| Path | What is inside | Count |
| --- | --- | --- |
| `ttf/` | Static TTF instances exported from the original variable fonts | 35 files |
| `woff2-original/` | Original variable WOFF2 files as shipped by Anthropic, with a `wght` axis | 5 files |

<details>
<summary>Unfold the filenames (it is a shy little thing, one click please)</summary>

`ttf/` lines up as `Family-Weight[Italic].ttf`:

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

Only five files live in `woff2-original/`, all variable with a weight axis:

```text
AnthropicMono.woff2
AnthropicSans-Italics.woff2
AnthropicSans-Romans.woff2
AnthropicSerif-Italics.woff2
AnthropicSerif-Romans.woff2
```

</details>

## Take it home

```bash
git clone https://github.com/Euphrosina/anthropic-fonts.git
```

That is the whole of it. No build, no releases, no CI; it just sits there quietly.

## How to use

For the web, the variable WOFF2 files are the easiest. Two `@font-face` rules behave very well:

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

For local typesetting, pick the weight you want inside `ttf/` and install it the usual way. Italic filenames carry `Italic`, roman ones do not, so they are easy to tell apart.

## Three tiny promises

- [ ] I only use these on my own machine or in my own small projects
- [ ] I will not use them commercially, redistribute them, or put them into a shipped product
- [ ] I remember the fonts belong to Anthropic, not to me

## Credit and takedown

- Upstream: [matthieuhuguet/anthropic-fonts](https://github.com/matthieuhuguet/anthropic-fonts)
- Rights to the fonts belong to Anthropic; this repo has no LICENSE file and signs no license on anyone's behalf
- If someone from Anthropic passes by and would like this taken down, just say the word; it will tidy itself up politely
- The upstream line "If you are from Anthropic and want this removed, just reach out." keeps its meaning here

## Little ledger

| Item | Value |
| --- | --- |
| Nature | fork, personal archive, not an official release |
| Releases | none, it does not enjoy crowds |
| CI and build | none, quiet as can be |
| LICENSE file | none, and no pretending otherwise |
| Default language | 简体中文 ([English](README.en.md) lives next door) |

---

The fonts belong to Anthropic. This is only a well-behaved little fork, lined up neatly. [简体中文主文档](README.md)
