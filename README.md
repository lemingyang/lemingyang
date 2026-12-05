# Leming Yang

全栈工程师（偏前端）· Remote-friendly
GitHub：[@lemingyang](https://github.com/lemingyang)
作品集：https://lemingyang.github.io/

6 年 Web 研发。前端更深，日常用 Vue 3 / TypeScript / React 做中后台、数据可视化和移动端 H5；后端能独立用 Spring Boot 把服务、接口和数据层落地，从需求走到上线。习惯把主链路做成 Playwright 发版门禁，也愿意为并发、丢点和大数据量渲染把方案做完整。

目前在看远程前端或全栈机会。

## 正在公开的案例

完整说明见 [作品集](https://lemingyang.github.io/)。

1. **样品申领与发放平台** — 全栈负责。用 Flowable 跑多级审批和自动拆任务，审批通过后回调下游；用状态机 + 分布式锁 + 幂等扛高峰并发写入；主链路用 Playwright 做发版回归。
2. **数据变更治理平台** — 独立从 0 到 1。把「申请 → 审批 → 受控执行 → 失败回滚 → 审计」做成可检索的闭环，避免有人直连生产库改数据。
3. **双端埋点 SDK** — SDK 负责人，从 0 到 1。解决关页丢点、请求风暴和多框架接入；压缩产物 73 KB，提供 Vue 2 / Vue 3 / React 示例。
4. **活动型 H5** — 前端负责人，独立交付。短周期、高峰值、弱网条件下，用 Nuxt 3 SSR 和路由级拆分做首屏，并补上 CSRF 与安全头。
5. **数据可视化中台** — 统一图表组件和主题；低代码侧支持拖拽生成 20+ 种图表和下钻联动，用虚拟列表和 Web Worker 处理大数据量卡顿。

## 技术栈

**前端**　Vue 3 / Vue 2、React、TypeScript、Pinia / Vuex、Element Plus、Ant Design Vue、Tailwind CSS、ECharts、Vite / Webpack / Rollup、Nuxt 3 SSR、Vant

**后端**　Java 17、Spring Boot、MyBatis-Plus、Flowable、MySQL、Redis、RESTful API、JWT / RBAC

**工程**　Docker、CI/CD、Git、Playwright E2E、Vitest / Jest

## 联系

先通过 GitHub 联系即可。
