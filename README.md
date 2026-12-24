# Codex Custom Pets (`codex-pets`)

自定义 Codex / ChatGPT Work Mode 智能伙伴精灵图仓库（官方 V2 规范：`1536×2288`，8×11 格，每格 `192×208`，透明 WebP/PNG）。

## 收录伙伴

### 奶娃 (`pets/naiwa`)

穿着明黄色毛绒青蛙连体衣、圆脸大眼的软萌小娃娃伙伴。

- 规格：V2（`1536×2288`，透明 WebP + 无损 PNG）
- 包含：9 组状态动画（`idle` / `running-right` / `running-left` / `waving` / `jumping` / `failed` / `waiting` / `running` / `review`）+ 独立 `neutral` 帧 + 16 方向顺时针眼神注视（`000°`–`337.5°`）

![奶娃全状态动图](pets/naiwa/previews/all-states.gif)

| 关键帧定格 | 16 方向注视循环 |
| :---: | :---: |
| ![关键帧定格](pets/naiwa/previews/motion-stills.png) | ![16方向注视循环](pets/naiwa/previews/look-loop.gif) |

更多预览：
- 总览接触表：[contact-sheet.png](pets/naiwa/previews/contact-sheet.png)
- 16 方向对照：[look-directions.png](pets/naiwa/previews/look-directions.png)
- 跳落衔接：[idle-to-jump-to-idle.gif](pets/naiwa/previews/idle-to-jump-to-idle.gif)
- 浏览器交互预览（支持鼠标跟随 16 方向注视）：克隆后打开 `pets/naiwa/previews/preview.html`

### kitty妹 (`pets/kitty-mei`)

穿着白色毛绒小猫连体帽、左耳戴红蝴蝶结、扎着双侧小辫子与红色背带裙的软萌女版小娃娃伙伴。

- 规格：V2（`1536×2288`，透明 WebP + 无损 PNG）
- 包含：9 组状态动画（`idle` / `running-right` / `running-left` / `waving` / `jumping` / `failed` / `waiting` / `running` / `review`）+ 独立 `neutral` 帧 + 16 方向顺时针眼神注视（`000°`–`337.5°`）

![kitty妹全状态动图](pets/kitty-mei/previews/all-states.gif)

| 关键帧定格 | 16 方向注视循环 |
| :---: | :---: |
| ![关键帧定格](pets/kitty-mei/previews/motion-stills.png) | ![16方向注视循环](pets/kitty-mei/previews/look-loop.gif) |

更多预览：
- 总览接触表：[contact-sheet.png](pets/kitty-mei/previews/contact-sheet.png)
- 16 方向对照：[look-directions.png](pets/kitty-mei/previews/look-directions.png)
- 跳落衔接：[idle-to-jump-to-idle.gif](pets/kitty-mei/previews/idle-to-jump-to-idle.gif)
- 浏览器交互预览（支持鼠标跟随 16 方向注视）：克隆后打开 `pets/kitty-mei/previews/preview.html`

## 本地安装方式（macOS）

将对应伙伴目录复制到 `~/.codex/pets/` 下，重启 Codex / ChatGPT 客户端即可在伙伴列表中选用：

```bash
mkdir -p ~/.codex/pets
cp -R pets/naiwa ~/.codex/pets/naiwa
cp -R pets/kitty-mei ~/.codex/pets/kitty-mei
```

> 提示：`pets/naiwa`、`pets/kitty-mei` 内的 `pet.json` 与 `spritesheet.webp` 均已符合官方 V2 目录结构，也可直接用于 `Pets` 插件上传至个人账号云端。
