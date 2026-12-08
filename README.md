# 《地理科学导论》（第二版）知识结构思维导图

单文件网页版思维导图，无任何外部依赖，可直接部署到 GitHub Pages 公开分享。

## 内容

- 依据白光润、高峻、卢松主编《地理科学导论》（第二版）（高等教育出版社，2023）编排
- 四章十八节，每章一条「本章主线」，每节下为核心概念与理论要点，可逐层展开到细分条目
- 68 个知识点卡片下方各附一句概念解释（定义、机制、地理意义），不是只有名词目录
- 第三层 160 个细分条目同样带一句说明（如总星系、海权论、代际公平），层层都有内容
- 默认展开到知识点层，打开即可直接读到解释，细分条目再点开查看
- 交互：点击卡片或圆点展开/收起、关键词搜索（自动展开并高亮）、缩放、「适应窗口」全览
- 自适应手机与电脑屏幕，打开即为全图概览

## 部署到 GitHub Pages（网页操作，无需命令行）

1. 在 GitHub 新建仓库，例如 `geo-mindmap`，权限选 **Public**（公开才能免费开 Pages）。
2. 进入该仓库，点 **Add file → Upload files**，把本文件夹内的 `index.html` 和 `.nojekyll` 一起拖入，提交（Commit changes）。
3. 打开 **Settings → Pages**，Source 选 **Deploy from a branch**，Branch 选 **main**、目录选 **/(root)**，点 **Save**。
4. 等 1–2 分钟刷新该页面，顶部会出现站点地址：`https://<你的用户名>.github.io/geo-mindmap/`
5. 这个地址就是分享链接，任何人打开都能看到导图，无需登录。

## 部署到 GitHub Pages（命令行方式）

```bash
git init
git add .
git commit -m "地理科学导论思维导图"
git branch -M main
git remote add origin https://github.com/<你的用户名>/geo-mindmap.git
git push -u origin main
```

推送完成后，仍需到 **Settings → Pages** 里把 Branch 设为 `main`、目录设为 `/(root)` 并保存。

## 维护说明

- 全部样式、数据、脚本都在 `index.html` 内；想改知识点，直接编辑文件中的 `DATA` 对象即可。
- `.nojekyll` 用于让 GitHub Pages 跳过 Jekyll 处理、原样输出静态文件，保留即可。
- 只改内容不改文件名，站点地址不会变；仓库改名为 `xxx.github.io` 时，地址会变为 `https://xxx.github.io/`。
- 页面不含任何个人身份信息，可直接公开。
