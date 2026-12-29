# Xiaoxiao® — 肖潇 · 个人数字档案

> 「这是我自己，而不是某公司的员工。」
>
> 一座属于个人开发者的非营利长期数字档案：安放亲手做过的小项目、思考文章、书影音热爱与访客留言。

- **在线地址**：<https://xiao1874.github.io>
- **代码仓库**：<https://github.com/xiao1874/xiao1874.github.io>

---

## 一、目录结构

```text
.
├── index.html                           # 站点主页面（单文件含全部样式、动效与交互）
├── favicon.svg                          # 浏览器标签页手绘头像图标
├── .nojekyll                            # 禁用 GitHub Pages 默认 Jekyll 处理，原样输出静态资源
├── .gitignore                           # 排除本地草稿与规划文档
├── README.md                            # 本项目维护与多机迁移手册
└── assets/
    └── covers/                          # 「文章」板块 16:9 暖黄手绘封面图
        ├── cover-independent-space.jpg
        ├── cover-vibe-coding.jpg
        ├── cover-plain-text.svg
        └── cover-now-notes.svg
```

---

## 二、换到其他电脑后如何继续开发？

### 方式 A：直接从 GitHub 拉取（最推荐）

1. **在新电脑配置 GitHub SSH 公钥**（只需做一次，如该电脑已配好可跳过）：
   ```bash
   ssh-keygen -t ed25519 -C "xiao1874@users.noreply.github.com" -f ~/.ssh/id_ed25519_github_xiao1874 -N ""
   cat ~/.ssh/id_ed25519_github_xiao1874.pub
   ```
   把输出的那一行公钥贴到 <https://github.com/settings/ssh/new> 保存，并在 `~/.ssh/config` 中追加：
   ```sshconfig
   Host github.com
       HostName github.com
       User git
       IdentityFile ~/.ssh/id_ed25519_github_xiao1874
       IdentitiesOnly yes
   ```
2. **拉取仓库并配置提交身份（隐私邮箱）**：
   ```bash
   git clone git@github.com:xiao1874/xiao1874.github.io.git personal_web
   cd personal_web
   git config user.name "Xiaoxiao"
   git config user.email "xiao1874@users.noreply.github.com"
   ```

### 方式 B：直接拷贝整个文件夹到新电脑

- 直接拷贝整个 `personal_web` 文件夹即可（包含 `.git`、本地私有的 `BLUEPRINT.md` 和全部素材）。
- 到新电脑后，按上面步骤 1 配好新电脑的 SSH 公钥（**切勿通过不安全渠道明文转发私钥**），即可正常 `git push`。

---

## 三、本地预览与日常修改速查

### 1. 本地预览
- 直接用浏览器双击打开 `index.html`；
- 或起一个本地静态服务查看：
  ```bash
  python3 -m http.server 8080
  ```
  浏览器访问 `http://localhost:8080`。

### 2. 常见内容修改位置（均在 `index.html` 内）
- **首屏标题与中英文介绍**：搜索 `Xiaoxiao<sup>®</sup>`、`INDIE DEVELOPER / BUILDER` 与脚本中的 `const i18n`
- **「造物」小项目卡片与详情**：搜索 `id="panel-products"`（卡片展示）和 `const projects =`（点击弹窗故事）
- **「热爱」书影音与好物**：搜索 `id="panel-shelf"` 和 `const shelfItems =`
- **「文章」列表与正文**：搜索 `id="panel-articles"` 和 `const articles =`（新增封面图放到 `assets/covers/`）
- **「关于我」与「此刻与轨迹」**：搜索 `id="panel-me"`
- **底部联系方式、隔离邮箱与公众号/抖音二维码**：搜索 `id="contact-section"`、`openSocialDialog` 和 `copyEmail`
- **板块按需亮灯**：页面首屏右下角点击「板块亮灯」可实时预览显隐；若需默认隐藏某板块，直接给对应 `.tab` 加 `hidden-mod` 类即可

---

## 四、修改后如何一键发布上线？

在项目根目录执行 3 行命令：

```bash
git add .
git commit -m "update: 更新内容描述"
git push
```

推送后约 **30 秒**，GitHub Actions（`pages build and deployment`）会自动发布，刷新 <https://xiao1874.github.io> 即可看到最新内容。

---

## 五、后续升级路线（TODO）

- [ ] **替换真实底料**：填入真实的小项目介绍、第一篇个人文章、书影音摘录、真实隔离个人邮箱
- [ ] **接入社媒二维码**：公众号与抖音开通后，将二维码图片放入 `assets/` 并在 `openSocialDialog()` 中替换占位框
- [ ] **接入真实访客留言本**：开启本仓库的 GitHub Discussions，并接入零后端的 [Giscus](https://giscus.app/zh-CN)
- [ ] **绑定独立域名**：选定独立域名后，在仓库 `Settings → Pages → Custom domain` 绑定（或接入 Cloudflare Pages 提升国内访问速度）
- [ ] **按需升级 Astro 工程**：当文章数量超过 10 篇时，可平滑升级为 `Astro + Markdown Content Collections + RSS`，保持当前视觉设计不变
