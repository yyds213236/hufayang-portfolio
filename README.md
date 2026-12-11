# 胡法洋 · 作品集网页

把飞书文档「胡法洋作品集」（token `VJTodhStmoK5PNxKO3xckdMznIf`）按文档现有章节整理成的一个单页静态作品集：10 个模块、25 张原图。
纯 HTML + CSS + 少量原生 JS，不依赖任何 CDN、字体或外链图片。https://yyds213236.github.io/hufayang-portfolio/

## 目录结构

```
作品集网页/
├── index.html    主文件（单页，含全部样式与脚本）
├── README.md     本说明
└── assets/       25 张从飞书文档下载的原图（01–25，按文档顺序命名）
```

## 本地打开

双击 `index.html` 即可，浏览器直接打开，断网也能看（图片都是相对路径）。

想在命令行验证一下：

```bash
cd "作品集网页"
open index.html
```

## 页面里有什么

| 区块 | 内容 | 配图 |
| --- | --- | --- |
| 01 账号主页 · 多平台 | 抖音 / 小红书 / 视频号 / B 站主页 | 01–04 |
| 02 受众画像 | 粉丝地域、性别、年龄、数据概览、八大人群占比 | 05–07 |
| 03 竞品账号分析 | 竞品达人数据表与标杆竞品 | 08–09 |
| 04 爆款作品 | 8 条爆款封面 | 10–17 |
| 05 爆款拆解 | 3 条最爆款的受众 / 收获 / 开头 / 结构 / 思路 | 无（文字卡片） |
| 06 选题库 | IP 编导灵感库的选题池 | 18 |
| 07 素材库 | 按画面类型归档的素材 | 19 |
| 08 个人学习库 | 素材工厂（素材与工具资源表） | 20 |
| 09 AI 视频制作 | 编导工作台 · 视频提取 | 21 |
| 10 AI 小工具 | 工具仓库、剪藏、克隆音、抖音主页设置模拟器 | 22–25 |

交互：桌面端左侧固定目录（锚点 + 滚动高亮）、点击图片开灯箱（← → 翻页，Esc 关闭）、窄屏自动隐藏目录。

## 发到 GitHub Pages（yyds213236）

1. 在 GitHub 上新建仓库，例如 `hufayang-portfolio`（Public，不要勾选初始化 README）。

2. 本地推送（在 `作品集网页/` 目录里执行）：

   ```bash
   git init
   git add .
   git commit -m "feat: 胡法洋作品集静态页"
   git branch -M main
   git remote add origin https://github.com/yyds213236/hufayang-portfolio.git
   git push -u origin main
   ```

3. 打开仓库 → **Settings → Pages** → Source 选 **Deploy from a branch** → Branch 选 `main`、目录选 `/ (root)` → Save。

4. 等 1 分钟左右，访问：

   ```
   https://yyds213236.github.io/hufayang-portfolio/
   ```

   注意访问时带末尾斜杠；`index.html` 是默认首页，不用写文件名。

5. 之后每次改完页面，`git add . && git commit -m "update" && git push` 就会自动重新发布。

### 几个注意点

- 仓库里图片合计约 23 MB，单个文件最大约 1.7 MB，都在 GitHub 单文件 100 MB 限制内，只是首次打开稍慢；想更快可以先用 `sips` 再压一轮。
- 如果以后换成带下划线的文件名（例如 `_next`）导致 404，在根目录加一个空的 `.nojekyll` 文件即可；当前结构不需要。
- 想换成自己的域名：Pages 里填 Custom domain，再在域名商处加 CNAME 记录。

## 更新内容的方式

文档有改动时，重新抓一次再覆盖即可：

```bash
~/.local/bin/lark-cli api GET "/open-apis/docx/v1/documents/VJTodhStmoK5PNxKO3xckdMznIf/blocks" --params '{"page_size":500}' > blocks.json
~/.local/bin/lark-cli api GET "/open-apis/drive/v1/medias/<file_token>/download" --output assets/01.jpg
```

正文改动直接编辑 `index.html` 对应 `<section>`；新增图片按序号续编到 `assets/`，再在对应网格里加一个 `<figure class="shot">`（`data-full` 指向原图，`data-cap` 是灯箱里的说明）。
