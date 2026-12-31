# UnitEconomics 推理成本单位经济学

> 推理成本单位经济学的单文件 Web 原型：把 token 单价、请求结构、缓存命中与边际成本拆开算清楚，看清一条 AI 链路到底赚不赚。

**在线阅读**：[GitHub](https://github.com/johboby/llm-unit-economics-mvp) ｜ [Gitee](https://gitee.com/deepcy/llm-unit-economics-mvp) ｜ [GitCode](https://gitcode.com/a313136031/llm-unit-economics-mvp)
**在线体验**：[Web 原型（GitHub Pages）](https://johboby.github.io/llm-unit-economics-mvp/)
**详细文档**：[docs/index.md](docs/index.md)

![GitHub](https://img.shields.io/badge/GitHub-johboby-181717?logo=github) ![Gitee](https://img.shields.io/badge/Gitee-deepcy-C71D23?logo=gitee) ![GitCode](https://img.shields.io/badge/GitCode-a313136031-0096FF) ![License](https://img.shields.io/badge/License-MIT-green)

## 项目简介

推理成本单位经济学的单文件 Web 原型：把 token 单价、请求结构、缓存命中与边际成本拆开算清楚，看清一条 AI 链路到底赚不赚。

**关键词**：单位经济学 · 推理成本 · token 成本 · 成本核算 · LLM · 毛利测算

## 功能特性

- 拆解 token 单价、请求结构、缓存命中与边际成本四个变量
- 按请求结构逐段计算输入/输出成本，缓存命中单独计价
- 毛利与定价联动：调售价/成本即时看单位经济模型变化
- 单文件 HTML，零依赖、零联网，打开即用

## 快速开始

直接用浏览器打开 `index.html` 即可，无需安装依赖。

## 目录结构

```
index.html                   单文件 Web 原型，全部逻辑内嵌
```

## 常见问题

**数据会离开我的电脑吗？**

不会。单文件页面，所有计算在浏览器本地完成，无任何网络请求。

**能算多步 Agent 链路吗？**

可以按请求逐段录入，把每一步的 token 结构拆开累加；MVP 定位是单链路测算，不做复杂编排。

## 相关项目

- [code2video](https://github.com/johboby/code2video) — 写清楚想要什么视频，自动安排镜头旁白字幕配乐并出片
- [publisher-skeleton](https://github.com/johboby/publisher-skeleton) — 本地、有审批、可恢复的半自动多平台发布工作台
- [handoff-mvp](https://github.com/johboby/handoff-mvp) — 异常时刻的无损转人工编排层

## 联系与交流

- **公众号**：揽月界（企业介绍与产品动态）
- **邮箱**：samhoclub@163.com
- **微信**：cy321one
- **博客**：https://johboby.github.io/lanyuejie-blog/
- **问题反馈**：提交 [Issues](https://github.com/johboby/llm-unit-economics-mvp/issues)，或通过邮箱/微信联系
