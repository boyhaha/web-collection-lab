---

# 最终学习计划（12–16 周，工程化路线）

---

## Phase 0：认知校准（1 天）

**目标**：把心态从“写爬虫脚本”切到“做采集系统”。

你需要接受三件事：

- 不存在“一套通用爬虫”
- 浏览器是工具，不是目标
- 稳定性 > 速度 > 花哨技巧

这一步不写代码，但很重要。

---

## Phase 1：真实 HTTP 与抓包能力（第 1–2 周）

### 目标产出

👉 **你能看懂一次浏览器请求，并用 Python 复现它**

### 学什么

- HTTP/HTTPS 请求结构（不是背概念）
- Cookie / CSRF / Session
- Chrome DevTools：Network + Application
- mitmproxy 基础

### 实战任务

- 选一个**国外新闻网站**（先别碰社交平台）
- 用浏览器打开 → 抓到内容接口
- 用 `httpx` 在 Python 中复现
- 成功返回相同 JSON / HTML

### 判断是否通过

- 你能解释清楚：
    - 哪些 header 是必须的
    - 哪些 cookie 真正起作用

---

## Phase 2：Playwright 浏览器自动化（第 3–4 周）

### 目标产出

👉 **浏览器能自动登录 + 抓到内容接口**

### 学什么

- Playwright（优先）
- Browser Context / Cookie / Storage
- Network request / response 监听
- Headless 与非 Headless 差异

### 实战任务

- 用 Playwright 登录一个平台（X 或 IG 较合适）
- 打开 feed 页面
- 在 network 里定位“返回内容的接口”
- 打印出 response body（JSON）

### 判断是否通过

- 你不靠 DOM，直接从接口拿到贴文数据
- 能稳定重复运行

---

## Phase 3：接口重放（关键阶段，第 5–6 周）

### 目标产出

👉 **不开浏览器 UI，也能持续抓数据**

### 学什么

- Cookie 从 Playwright → httpx
- Token / CSRF 抽取
- GraphQL 请求结构（doc_id / variables）
- 请求失败判定（403 / 空数据）

### 实战任务

- Playwright 只负责：
    - 登录
    - 初始化一次会话
- httpx 负责：
    - 请求 feed 接口
    - 翻页（cursor）
- 连续抓 ≥ 50 页不翻车

### 判断是否通过

- 关掉 Playwright 页面
- httpx 仍然能跑一段时间

> 这一阶段你就已经“不是新手爬虫了”。
> 

---

## Phase 4：JS 逆向（按需， 第 7–9 周）

### 目标产出

👉 **能搞定一个加密参数，不追求全面**

### 学什么

- Webpack bundle 定位技巧
- 参数生成函数定位
- JS → Python / Node 迁移
- 浏览器 Console 调试

### 实战任务

- 找一个接口：
    - 不带签名就 403
- 找到参数生成位置
- 用 Python 或 Node 复现
- 请求成功返回数据

### 重要原则

- **只逆一个参数**
- 不追求优雅，只追求可复现

---

## Phase 5：视频与媒体（第 10–11 周）

### 目标产出

👉 **能稳定获取公开视频资源（不是 UI）**

### 学什么

- m3u8 / dash 基础
- 分片下载
- 签名 URL 的生命周期
- CDN 差异

### 实战任务

- 从 YouTube / TikTok 抓一个公开视频
- 不靠网页播放器
- 能解释清楚视频是怎么拼出来的

---

## Phase 6：反爬与稳定性（第 12–14 周）

### 目标产出

👉 **系统不会“跑一会儿就死”**

### 学什么

- 浏览器指纹基础
- 请求节奏控制
- 账号 / IP 轮换思路
- 风控信号识别

### 实战任务

- 连续运行 24 小时
- 自动检测失败
- 自动重启会话

---

## Phase 7：系统化（第 15–16 周）

### 目标产出

👉 **一个最小可用采集系统**

### 你应该具备的模块

- 登录模块
- 会话管理
- 采集调度
- 数据存储
- 日志与回溯

[Image](https://www.researchgate.net/publication/339261624/figure/fig2/AS%3A870722259910662%401584607772473/Distributed-web-crawler-structure.ppm)

![Image](https://www.researchgate.net/publication/347999311/figure/fig1/AS%3A981784602877953%401611087098696/Architecture-of-web-scraping.jpg)

![Image](https://assets.bytebytego.com/diagrams/0157-data-pipeline-overview.png)

---

## 平台推进顺序（别反着来）

1. 国外新闻站（无登录）
2. X（结构相对清晰）
3. Instagram
4. Facebook
5. YouTube / TikTok（视频）

---
