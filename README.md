# 小芽 · 亲子沟通助手

## 项目结构

```
xiaoye/
├── api/
│   └── chat.js          # Vercel Serverless 函数（保护 API Key）
├── public/
│   └── index.html       # 前端页面
├── vercel.json          # Vercel 配置
└── README.md
```

---

## 部署步骤（Vercel，免费）

### 第一步：准备代码仓库

1. 打开 [github.com](https://github.com)，新建一个仓库（比如叫 `xiaoye`）
2. 把这个 `xiaoye` 文件夹里的所有文件上传上去（或用 git push）

### 第二步：部署到 Vercel

1. 打开 [vercel.com](https://vercel.com)，用 GitHub 账号登录
2. 点击 **"Add New Project"**
3. 选择你刚才创建的 `xiaoye` 仓库
4. 在 **"Root Directory"** 填入：`.`（保持默认）
5. **Framework Preset** 选择：`Other`
6. 点击 **Deploy**

### 第三步：添加 API Key（关键！）

部署完成后：

1. 在 Vercel 项目页面，点击 **Settings → Environment Variables**
2. 添加一个变量：
   - **Name**：`ANTHROPIC_API_KEY`
   - **Value**：你的 Anthropic API Key（从 [console.anthropic.com](https://console.anthropic.com) 获取）
3. 点击 **Save**
4. 回到 **Deployments**，点击 **Redeploy** 让环境变量生效

### 第四步：访问

Vercel 会给你一个免费域名，类似：
```
https://xiaoye-xxx.vercel.app
```

你可以在 **Settings → Domains** 里绑定自己的自定义域名。

---

## 功能说明

| 功能 | 说明 |
|------|------|
| 对话历史 | 自动保存到浏览器本地（localStorage），最多 30 条 |
| 新对话 | 点击侧边栏「＋ 新对话」开启 |
| 加载历史 | 点击历史记录可恢复之前的对话 |
| 移动端 | 全面适配，侧边栏改为抽屉式 |
| API Key 安全 | Key 存在服务端环境变量，前端不暴露 |

---

## 本地开发（可选）

```bash
# 安装 Vercel CLI
npm i -g vercel

# 在项目根目录
vercel dev
```

本地开发时会自动读取 `.env.local` 文件，新建一个：

```
ANTHROPIC_API_KEY=sk-ant-xxxxxxx
```
