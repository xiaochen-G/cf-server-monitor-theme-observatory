# Observatory · 静默观测站

为 [CF-Server-Monitor](https://github.com/huilang-me/CF-Server-Monitor) 编写的第三方主题，浅薰衣草星云底、方角细边、紫青渐变，配 Sora / JetBrains Mono / Noto Sans SC 字体。静默观测，信号常在。

## 功能

- **总览**：在线节点 / 需关注 / 实时吞吐 / 累计传输四卡（在线点阵、到期提醒）、待关注条、公告条、节点阵列（搜索 / 状态筛选 / 排序 / 分组筛选）
- **值班室**：按分组分房间、工位状态（工作 / 吃紧 / 告警 / 摸鱼 / 离线）、本房间概览、工位表、值班日志、小剧场图鉴
- **流量**：累计上传 / 下载 / 双向 / 实时吞吐、吞吐柱状图、24 小时排行、节点流量明细
- **链路**：三网 + BGP 拨测矩阵（延迟柱 + 丢包率）、拨测目标
- **星图**：地区 / 在线 / 三网中位 / 离线概览、节点星图、地区实时下行
- **账本**：月均合计 / 年度估算 / 下次续费 / 剩余价值 / 30 天内续费、续费日历、月均构成、账单明细
- **详情页**：负载曲线与历史图表（CPU / 内存 / 网络 / 磁盘 / 连接 / 三网延迟，1h / 6h / 24h / 7d 切换）
- 深浅色自动切换、动效开关、手机端完整适配

## 使用方法

在 CF-Server-Monitor 面板后台「主题商店」的自定义主题地址中填入本仓库地址即可：

```
https://github.com/xiaochen-G/cf-server-monitor-theme-observatory
```

也可以填带 commit 的固定版本地址（`https://github.com/xiaochen-G/cf-server-monitor-theme-observatory/tree/<commit>`），避免上游更新影响现行效果。应用后等约 60 秒再保存配置，并刷新确认主题地址没有回退。

站名、公告等读取面板自身配置（`site_title`、`announcement`），主题内无硬编码。

## 说明

- 仅使用官方公开 API（`/api/config`、`/api/servers`、`/api/server`、`/api/history/all`、WebSocket `/api/ws`），遵循上游 [theme-develop.md](https://github.com/huilang-me/CF-Server-Monitor/blob/main/theme-develop.md) 规范
- 目录结构：`index.html` + `assets/app.css` + `assets/app.js`，无构建步骤
- 国旗走面板自带 `/flags/<code>.svg`
- 截图：暂未附图，效果以实际面板为准（浅色星云底 + 少女插画 Hero + 六页导航）

## 致谢

灵感来自 Komari 的 NanoMuse「静默观测站」主题风格；本主题代码与插画均为原创，未复制其源码与素材。感谢 CF-Server-Monitor 上游项目。
