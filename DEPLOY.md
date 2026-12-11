# 部署状态与维护说明

仓库：`https://github.com/heorion/nwpu-sltj-szfx-2026`
站点：**`https://heorion.github.io/nwpu-sltj-szfx-2026/`**

> ✅ 已于 2026-12-11 完成部署：`main` 分支推送成功，Pages 的 `build_type` 已设为
> `workflow`，首次 Actions 运行 `success`，首页与三份 PDF 线上均返回 HTTP 200。

---

## 一、当前配置（已生效，无需再操作）

| 项目 | 值 |
|---|---|
| 分支 | `main`（远程跟踪已配置） |
| Pages Source | **GitHub Actions**（`build_type: workflow`） |
| 部署工作流 | `.github/workflows/deploy.yml` → 发布 `site/` 目录 |
| HTTPS | 已强制启用 |

git 本地配置：`remote.origin.url`、`remote.origin.fetch`、`branch.main.remote`、
`branch.main.merge` 均已设好。代理走 Clash `127.0.0.1:7890`。

---

## 二、日常更新流程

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

推送后等 Actions 跑完（约 1 分钟），刷新站点即可看到更新。

### 如果部署失败在 `deploy-pages` 这一步

典型报错：

```
##[error]Fetching artifact metadata failed. Is githubstatus.com reporting issues...
##[error]No artifacts named "github-pages" were found for this workflow run.
```

这**通常不是配置问题**，而是 GitHub 侧临时故障（artifact 元数据拉取失败）。
注意看前面 `upload-pages-artifact` 那一步往往是 `success` 的。

处理方式：在 Actions 页面打开失败的运行，点右上角 **Re-run all jobs** 即可，
一般重跑一次就过。若连续多次失败，检查 Settings → Pages 的 Source 是否仍为
`GitHub Actions`（若被改动会退回 branch 模式）。

### 推送凭据

本次部署使用的 token **没有保存到任何文件或 git config**，已在会话中作废。
下次推送时重新提供凭据，二选一：

```bash
# 方式 A：临时凭据文件（用完即删）
printf 'protocol=https\nhost=github.com\nusername=heorion\npassword=<你的token>\n\n' > .git/.wbtmp
git -c credential.helper="store --file=.git/.wbtmp" push
rm -f .git/.wbtmp

# 方式 B：长期凭据（明文存于用户目录，谨慎）
git config --global credential.helper store
git push        # 首次输入用户名 heorion + token 作为密码
```

---

## 三、本地构建脚本

| 脚本 | 作用 |
|---|---|
| `.build/md2pdf.py` | md → 带样式的 HTML → Chrome 无头打印 PDF（`--print-to-pdf`） |
| `.build/build_site.py` | 复制资源到 `site/`，并把 PDF 下载卡片区注入首页 |

两者均在 `.gitignore` 中，只在本地运行。依赖：Python 3.13 + Chrome
（路径 `C:\Program Files\Google\Chrome\Application\chrome.exe`）。

> 本机没有 pandoc / xelatex / weasyprint，所以走 Chrome 打印这条路线。

---

## 四、验证清单

- [x] 首页 `https://heorion.github.io/nwpu-sltj-szfx-2026/` 返回 200
- [x] `assets/1_知识点统计.pdf` — 643 KB
- [x] `assets/2_试卷题目知识点对应.pdf` — 1044 KB
- [x] `assets/3_考点考频与分值分布统计.pdf` — 439 KB
- [ ] 手机浏览器抽查布局（建议自行确认一次）

---

## 五、自定义域名（可选）

1. Settings → Pages → Custom domain 填入域名
2. DNS 添加 CNAME 记录指向 `heorion.github.io`
3. 勾选 Enforce HTTPS（证书签发需几分钟到几小时）
