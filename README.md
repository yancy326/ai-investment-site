# AI 投研助手静态站

这是一个可直接部署的静态网站目录。入口文件是 `index.html`，不需要后端、不需要构建命令。

## 本地预览

在当前目录运行：

```bash
cd /Users/dxm/Documents/探索/ai-investment-site
python3 -m http.server 4173
```

然后浏览器打开：

```text
http://localhost:4173
```

## 最快让别人访问：Netlify Drop

适合临时演示，几分钟内可以拿到公开链接。

1. 打开 https://app.netlify.com/drop
2. 把整个 `ai-investment-site` 文件夹拖进去
3. 等上传完成，Netlify 会给你一个公开网址
4. 把这个网址发给别人即可

注意：免费临时链接通常可以长期访问，但域名是随机的。要自定义域名，需要注册 Netlify 账号并绑定域名。

## 推荐长期方案：GitHub + Vercel

适合后续继续迭代、接入真实数据、多人协作。

1. 在 GitHub 新建一个仓库，比如 `ai-investment-site`
2. 只上传 `ai-investment-site` 目录里的内容，不要上传整个 `/Users/dxm/Documents/探索`
3. 打开 https://vercel.com/new
4. 选择刚才的 GitHub 仓库
5. Framework Preset 选择 `Other`
6. Build Command 留空
7. Output Directory 留空或填 `.`
8. 点击 Deploy

部署完成后，Vercel 会生成类似下面的网址：

```text
https://ai-investment-site.vercel.app
```

以后你修改 `index.html` 并推送到 GitHub，Vercel 会自动重新部署。

## 也可以用 GitHub Pages

适合完全免费、简单公开展示。

1. 在 GitHub 新建仓库
2. 上传 `ai-investment-site` 目录里的所有文件
3. 进入仓库 `Settings` -> `Pages`
4. Source 选择 `Deploy from a branch`
5. Branch 选择 `main`，目录选择 `/root`
6. 保存后等待几分钟

访问地址通常是：

```text
https://你的用户名.github.io/仓库名/
```

## 上线前注意

当前页面使用演示数据，只适合作为产品原型展示。真正上线为投研工具时，建议补齐：

- 合规免责声明和风险揭示
- 真实新闻、行情、基金持仓数据源
- 用户风险测评和适当性规则
- 数据来源、生成时间、审计日志
- 后端接口和权限控制
