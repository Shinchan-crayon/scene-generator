---
name: scene-generator
description: 根据口播文案.md 和 runtime/asr.json 生成 Remotion 可用的视频场景时间轴 runtime/scenes.json，定义每段画面内容、关键词、卡片、字幕和节奏。
---

# 视频场景生成

把口播内容和 WhisperX 时间戳转换成视频脚本。

## 输入

```text
口播文案.md
runtime/asr.json
```

## 输出

```text
runtime/scenes.json
```

## 生成内容

每个场景至少包含：

- 开始时间
- 结束时间
- 主标题或主表达
- 关键短语
- 字幕文本
- 视觉意图

推荐视觉意图：

```text
title_card
keyword_cards
metric_hero
comparison_cards
timeline
quote_card
summary_card
```

## 规则

- 不依赖图片。
- 不要求用户提供素材包。
- 画面不能只有长段文字。
- 每个场景只表达一个主要信息。
- 时间轴必须来自 WhisperX，不要手工猜时间。
