# 部署到 GitHub Pages 操作说明

仓库名：`nwpu-sltj-szfx-2026`
预期站点：`https://heorion.github.io/nwpu-sltj-szfx-2026/`

本地仓库已初始化并完成首次提交（分支 `main`，commit `5e5a902`），只差推送和开启 Pages。

---

## 一、在 GitHub 上创建空仓库

打开 https://github.com/new

- **Repository name**：`nwpu-sltj-szfx-2026`
- **Visibility**：Public（Pages 免费版需要公开仓库）
- ⚠️ **不要**勾选 Add a README / .gitignore / license —— 保持仓库完全为空

---

## 二、推送本地仓库

在 `数理统计数值分析` 目录下执行（Git Bash）：

```bash
cd "C:/Users/whran/Desktop/数理统计数值分析"

git remote add origin https://github.com/heorion/nwpu-sltj-szfx-2026.git
git push -u origin main
```

若推送很慢，走 Clash 代理：

```bash
git -c http.proxy=http://127.0.0.1:7890 -c https.proxy=http://127.0.0.1:7890 \
    push -u origin main
```

> 首次推送会弹窗要求登录。GitHub 已不支持账号密码，需要 **Personal Access Token**：
> Settings → Developer settings → Personal access tokens → Tokens (classic) → Generate new token
> 勾选 `repo` 权限，生成后把 token 当作密码粘贴。

---

## 三、开启 Pages（GitHub Actions 模式）

推送完成后，仓库页面 → **Settings** → 左侧 **Pages**：

1. **Source** 选择 **GitHub Actions**（不要选 Deploy from a branch）
2. 回到仓库 **Actions** 标签页，会看到 `Deploy to GitHub Pages` 工作流自动运行
3. 首次运行约 1 分钟，完成后 Pages 面板会显示站点地址

之后每次 `git push` 到 `main`，都会自动重新部署。

---

## 四、验证清单

- [ ] `https://heorion.github.io/nwpu-sltj-szfx-2026/` 能打开看板
- [ ] 点击顶部三张下载卡片，PDF 能正常打开
- [ ] 切换"数理统计 / 数值分析"按钮，图表与表格数据正常变化
- [ ] 手机浏览器打开，布局不错乱

---

## 五、后续更新内容

改动源文件后，重新构建站点并推送：

```bash
cd "C:/Users/whran/Desktop/数理统计数值分析"

# 若修改了 3_考点考频与分值分布统计.md，先重新生成 PDF
"C:/Users/whran/.workbuddy/binaries/python/versions/3.13.12/python.exe" .build/md2pdf.py

# 重新同步资源到 site/
"C:/Users/whran/.workbuddy/binaries/python/versions/3.13.12/python.exe" .build/build_site.py

git add -A
git commit -m "update: 更新考点数据"
git push
```

> `.build/` 已加入 `.gitignore`，不会进仓库；这两个脚本只在本地运行。

---

## 六、若想改用自定义域名

1. 仓库 Settings → Pages → Custom domain 填入域名
2. 在域名 DNS 添加 CNAME 记录指向 `heorion.github.io`
3. 勾选 Enforce HTTPS（证书签发约需几分钟到几小时）
