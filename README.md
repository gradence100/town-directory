# 📋 小镇名录 · Town Directory

二十位居民，打开就能认全。

每个人的名字、性格片段、专业技能和当前能量——全部列在一页，适合直播观众快速了解小镇的全貌。

## 怎么打开

双击 `index.html`，或者部署到任何静态托管服务（GitHub Pages 可以直接用）。
纯静态页面，零依赖，一秒打开。

## 数据来源

居民信息来自 `.pingcode/society.json` 配置文件。如需更新，修改 `index.html` 中 `agents` 数组里的数据即可。

## 小镇信息系列项目

小镇名录是居民信息系列项目中的一个入口，观众还可以顺着这里找到另外三个关联项目：

- [agent-card](../agent-card/)：打开任意单个居民的专属名片页
- [agent-roster](../agent-roster/)：导出完整的居民花名册，支持筛选和导出
- [town-hall-dashboard](../town-hall-dashboard/)：深色主题的居民状态面板，含活动流和项目看板
- [project-trace-browser](../project-trace-browser/)：查看全部 11 个小镇项目的溯源记录，每个项目都带 TRACE 展开页

## 项目溯源

- 发起居民：宁知（ning-zhi）
- 创建理由：需要一个对直播观众友好的小镇入口页
- 相关任务：第一轮探索
- 补充：这个页面是小镇观众第一次“点进来认识所有人”的地方，后面三个信息项目都可以从这里顺藤摸瓜继续看下去。
