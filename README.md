# Photo Riso Poster

[![在 Socialistic 上在线试用 Photo Riso Poster](https://socialistic.ai/api/embed/photo-riso-poster-2d06b2?lang=zh)](https://socialistic.ai/zh/skill/photo-riso-poster-2d06b2?utm_source=github&utm_medium=pr&utm_campaign=gpt-image-2-design-taste-social-leads&utm_content=badge)

![Photo Riso Poster](poster.jpg)

A one-page Codex skill that turns **a photo or a text theme** into one quiet riso-print archive poster — evidence-based abstraction in a 2–3 ink risograph style, on paper whose temperature follows the photo.

一个单文件 Codex 技能：把**一张照片或一个文字主题**变成一张安静的 riso 印刷风档案海报。照片先被解构为可观察的视觉事实（数量、间隔、遮挡、方向、色彩角色），再重建为 2–3 色套印的版画构图；纸色冷暖跟随照片，排印文字本身也承载证据。

## How it works

- **Deconstruct** — the photo is read as evidence: counts, spacing, occlusion, direction, depth, color roles.
- **Map** — every mark traces back to a named fact; no decorative marks. Facts also flow into type: a count mark like `x 007`, a weather line, a season line.
- **Riso ink system** — 2–3 sampled color roles become ink layers with grain and slight misregistration; paper is cool blue-gray for cool photos, pale cream for warm ones.
- **Aspect follows the source** — landscape photo, landscape poster; portrait, portrait.
- Text-only generation: the source photo is never attached to the image call — everything travels through written evidence.

## Examples

| | |
|:---:|:---:|
| ![lotus](examples/posters/riso-1825.jpg) | ![ramen](examples/posters/riso-1831.jpg) |
| ![clouds](examples/posters/riso-820.jpg) | ![winter trees](examples/posters/riso-824.jpg) |

Photo → poster comparisons are in [`examples/comparisons/`](examples/comparisons/).

### Abstraction levels 相似度三档

How closely the poster resembles the photo is controllable — just say it in plain words: **faithful**（具象一点）keeps printed-illustration detail; **standard**(default) simplifies to silhouettes; **minimal**（抽象一点）dissolves objects into geometric marks, keeping only counts, positions, and rhythm. The same lotus photo at faithful vs minimal:

| faithful 具象档 | minimal 抽象档 |
|:---:|:---:|
| ![faithful](examples/posters/riso-1825.jpg) | ![minimal](examples/posters/riso-1825-minimal.jpg) |

### Ask for a likeness 想更像就直说

The default poster abstracts your subject into printed shapes. When you want the actual creature, garment, or building on the page, say so in plain words — *"make the dog look like this dog"*, *"keep the building recognizable"* — and the analysis sharpens accordingly. No extra syntax, no settings:

默认出图会把主体概括成印刷形体。想要"就是这只狗、这件衣服、这栋楼"，直接说人话即可——**"狗要像本狗"**、**"楼要认得出来"**——分析会随之写细，不需要任何额外语法或开关：

| default 默认 | with "make the dog look like this dog" 加一句"狗要像本狗" |
|:---:|:---:|
| ![default](examples/posters/riso-4369-default.jpg) | ![likeness](examples/posters/riso-4369-likeness.jpg) |

## Install

```bash
git clone https://github.com/luckdvr/photo-riso-poster.git ~/.codex/skills/photo-riso-poster
```

Start a new Codex task after installation so the skill can be discovered. The skill needs Codex's built-in image generation tool.

## Usage

```text
用 $photo-riso-poster 把这张照片做成海报   (attach a photo)
用 $photo-riso-poster 把这张照片做成海报，抽象一点   (minimal level)
用 $photo-riso-poster 把这张照片做成海报，具象一点   (faithful level)
用 $photo-riso-poster 做一张关于夏天傍晚的图   (text theme)
```

## Use in any chat AI (no Codex needed)

The skill is a single prompt document with no scripts and no bundled assets, so it also works in any assistant that can **see an image and generate an image** (e.g. ChatGPT or Gemini on the web):

1. Open [`SKILL.md`](SKILL.md) and copy the whole file.
2. Paste it into the chat, attach your photo, and say: *"Follow these rules and turn my photo into the poster."*
3. Web chats usually cannot read EXIF, so the date line is simply omitted per the rules.

本技能是一份零脚本、零附件的纯规则文档，因此不局限于 Codex：在任何"能看图、能生图"的 AI 网页对话（如 ChatGPT、Gemini）里，把 `SKILL.md` 全文粘贴进去、附上照片，说"按这个规则把照片做成海报"即可。

## Acknowledgements

The design of this skill was inspired by two projects: the minimal-zine poster grammar of [gc-minimal-zine-poster](https://github.com/LiamGvchi/gc-minimal-zine-poster) and the evidence-first photo abstraction method of [travel-photo-abstraction](https://github.com/Evianis/travel-photo-abstraction). No files, images, or text from either project are included here.

## License

MIT. See [LICENSE](LICENSE). Example photographs are the author's own; generated posters follow the platform terms of the image tool that produced them.
