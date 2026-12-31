# UnitEconomics 推理成本单位经济学 · 项目详解

> 推理成本单位经济学的单文件 Web 原型：把 token 单价、请求结构、缓存命中与边际成本拆开算清楚，看清一条 AI 链路到底赚不赚。

## 项目定位

推理成本单位经济学的单文件 Web 原型：把 token 单价、请求结构、缓存命中与边际成本拆开算清楚，看清一条 AI 链路到底赚不赚。

## 核心能力

- 拆解 token 单价、请求结构、缓存命中与边际成本四个变量
- 按请求结构逐段计算输入/输出成本，缓存命中单独计价
- 毛利与定价联动：调售价/成本即时看单位经济模型变化
- 单文件 HTML，零依赖、零联网，打开即用

## 上手指南

直接用浏览器打开 `index.html` 即可，无需安装依赖。

## 目录说明

| 路径 | 说明 |
|---|---|
| `index.html` | 单文件 Web 原型，全部逻辑内嵌 |

## 常见问题

**数据会离开我的电脑吗？**

不会。单文件页面，所有计算在浏览器本地完成，无任何网络请求。

**能算多步 Agent 链路吗？**

可以按请求逐段录入，把每一步的 token 结构拆开累加；MVP 定位是单链路测算，不做复杂编排。

## 相关仓库

- [code2video](https://github.com/johboby/code2video)
- [publisher-skeleton](https://github.com/johboby/publisher-skeleton)
- [handoff-mvp](https://github.com/johboby/handoff-mvp)

## 支持与交流

- 公众号：揽月界
- 邮箱：samhoclub@163.com
- 微信：cy321one
- 博客：https://johboby.github.io/lanyuejie-blog/
