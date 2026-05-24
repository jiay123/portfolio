# 部署指南 + 获客方案

## 一、部署到 GitHub Pages（免费，推荐）

```bash
# 1. 在 GitHub 建一个新仓库，叫 username.github.io
#    （username 替换成你的 GitHub 用户名）

# 2. 把 portfolio/ 文件夹内容推到仓库
cd portfolio
git init
git add .
git commit -m "init: portfolio site"
git remote add origin https://github.com/你的用户名/你的用户名.github.io.git
git push -u origin main

# 3. 等1分钟，访问 https://你的用户名.github.io
#    你的作品集就上线了
```

**其他免费平台：**
| 平台 | 优点 | 操作 |
|------|------|------|
| **Vercel** | 全球CDN，自动HTTPS | 安装vercel CLI → `vercel` 回车 |
| **Netlify** | 拖拽上传 | 把portfolio文件夹拖到 netlify.com |
| **Cloudflare Pages** | 速度最快 | 连接Git仓库自动部署 |

## 二、谁来买单（目标客户）

| 客户画像 | 痛点 | 你提供的价值 |
|---------|------|------------|
| **知识付费博主** | 课程只有PDF/录播，学员容易弃课 | HTML互动课件 + 每课短视频预告 |
| **SaaS 产品经理** | 官网文档没人看，客户看不懂功能 | 交互式产品说明书 + 功能演示视频 |
| **开源项目作者** | 项目介绍页太简陋，star涨得慢 | 酷炫项目页 + GitHub数据卡片 + 推广视频 |
| **咨询顾问** | 方案PPT发过去客户看不懂 | 可交互方案页 + 核心结论前置 + 案例展示 |
| **教育机构讲师** | 课件老旧，学生反馈不好 | HTML化课件 + 分层学习 + 进度追踪 |

## 如何在 GitHub 上找到並聯繫開源作者

GitHub **沒有私信（DM）功能**，但有這三種方式可以接觸到作者：

### 方式一：Issues（公開，但最有效）
去目標項目的 GitHub 頁面 → Issues → New Issue
標題寫得像建議而不是廣告：
> "Suggestion: A showcase page for your project"
> 
> Hi, I really like your project. I make interactive HTML showcase pages + short promo videos for open source projects. If you're interested, check out my portfolio: [你的作品集鏈接]
> 
> Free of charge for projects I personally like. Let me know!

### 方式二：作者個人資料裡的聯絡方式
點作者頭像進個人頁，看：
- ✉️ **Email**（如果公開了，直接發郵件）
- 🐦 **Twitter/X 鏈接**（去推上私信）
- 💼 **LinkedIn**（領英上發送好友邀請+短訊）
- 🌐 **個人網站**（通常有 Contact 頁面）

### 方式三：Discussions / 社群
如果項目開通了 GitHub Discussions，去那裡發帖：
> "I built a showcase page for your project, check it out!"
> 這種分享姿態比推銷更容易被接受。

### 一句話模板（私信/郵件）
> Hi [作者名], I'm a big fan of [項目名]. I create interactive HTML pages + short videos to help open source projects get more attention. I made one for [類似項目] and the author loved it. Want to see what yours would look like? Here's my portfolio: [你的鏈接]

## 怎麼获客（推广渠道）

**公众号（你的主阵地）：**
1. 发一篇「我把PPT换成了HTML，效果炸了」的案例文
2. 菜单栏挂作品集链接
3. 每条视频评论区置顶 "交互式HTML版在公众号"

**短视频平台（抖音/小红书/B站）：**
1. 发「一个HTML页面如何干掉PPT」的对比演示
2. 视频末尾引导关注公众号
3. 文案钩子：你还在用PPT？试试这个

**知乎/即刻：**
1. 回答「有哪些让你惊呼的HTML页面？」
2. 回答「知识付费怎么做内容升级？」
3. 带上作品集链接

## 四、定价策略

| 服务项 | 价格 | 交付物 |
|--------|------|--------|
| 单篇文章 → HTML | ¥299 | 交互式页面 + 部署链接 |
| 单篇文章 → HTML + 视频 | ¥599 | HTML页面 + 2分钟视频 + QC报告 |
| 系列课程打包（5篇起） | 每套¥3999 | 统一设计的系列页面 + 每课视频 |

**话术建议：**
> "你花2小时写一篇公众号文章，阅读量可能只有500。但如果你把它做成HTML + 视频，客户可以「浏览」你的思维模型——这比任何PPT都有说服力。"

## 五、文件结构

```
portfolio/
├── index.html            ← 作品集主站（首页）
└── projects/
    └── immich.html       ← Immich Demo 项目页（可复制更多）
```

**后续扩展：** 同一个文章再多做几页项目页，放在 `projects/` 文件夹下，主站案例区加链接即可。
