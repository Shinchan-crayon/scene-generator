# 视频场景生成

> Shin-video AI 员工体系中的「场景策划」Skill。它不是孤立提示词，而是整条文章转口播视频流水线的一环。

## 它能解决什么问题

只有字幕时间戳还不能做视频。这个 Skill 把口播文案和 ASR 时间轴拆成 scenes，标记每段的视觉意图、关键词、节奏和候选视觉配方。

## 它在工作流里的位置

**阶段：** 第 5 步：时间轴转场景

**上游：**
- whisperx-transcriber

**下游：**
- subtitle-rhythm-builder
- remotion-video-director

## 输入什么

- 口播文案.md
- runtime/asr.json

## 输出什么

- runtime/scenes.json

## 背后由哪些能力组成

这个 Skill 自身负责：

- 把长口播拆成可渲染片段
- 为每段生成关键词和视觉意图
- 给导演层提供候选 sceneType 和 motionVariant

它通常由 `shin-video-director` 总控调用，也可以在当前项目材料已经准备好时单独调用。

## 每个 Skill 的作用

在完整 AI 员工体系里，本 Skill 的职责是：**场景策划**。

它不负责：

- 不是最终导演方案
- 不直接生成 style-profile
- 不直接渲染 MP4

## 演示截图 / 视频

![Shin-video Demo](docs/demo/style-comparison.png)

演示重点：演示截图展示 scenes.json 的片段结构。

完整视频 Demo 建议放在总控仓库或 ThinkAI Skill 页面中展示；单个 Skill 仓库保留截图和阶段说明，避免每个子仓库重复放大视频文件。

## 适合谁买

需要把音频时间轴转成视频结构的人。

## 下载 / 安装方式

```bash
npx skills add https://github.com/Shinchan-crayon/scene-generator
```

安装后，在支持 Skill 的 Agent 中说：

```text
请使用 视频场景生成，继续处理当前 Shin-video 项目。
```

## 付费版本和定制服务入口

- 免费版：安装本 Skill，按本地 Shin-video 工作流手动配置运行。
- 付费版：可提供整套工作流安装包、环境部署协助、示例项目和远程排障。
- 定制服务：可按行业定制口播风格、导演规则、Remotion 模板、品牌视觉系统和 ThinkAI 上架页面。

咨询入口：ThinkAI Skill 广场 / GitHub Issues / 私信定制咨询

## 验收标准

使用本 Skill 后，至少要能确认：

- 已正确生成或推进到：runtime/scenes.json
- 没有绕过它的上游依赖。
- 没有把本 Skill 明确不负责的事情混进来。
- 出错时能说清楚卡在哪个输入或环境条件上。

## 能力边界

- 不是最终导演方案
- 不直接生成 style-profile
- 不直接渲染 MP4

Shin-video 追求的是「可维护的本地视频生成工作流」，不是把所有能力塞进一个万能提示词。这个 Skill 只负责自己这一段，完整成片需要配合其它 AI 员工和本地 Shin-video 项目。
