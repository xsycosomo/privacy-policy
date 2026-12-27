# 《今天城主不在家》隐私政策页面

这个仓库用来托管《今天城主不在家》的隐私政策页面，供 TapTap 后台填写「隐私政策链接」使用，也便于游戏内弹窗与线上链接内容保持一致。

## 文件

- `index.html`：隐私政策正文（单文件、无外部资源，手机端自适应）

## 发布为公开链接（GitHub Pages）

1. 在 GitHub 新建一个公开仓库（public），例如 `privacy-policy`。
2. 在本目录执行：

   ```bash
   git remote add origin https://github.com/<你的用户名>/privacy-policy.git
   git branch -M main
   git push -u origin main
   ```

3. 打开仓库 Settings → Pages：
   - Source 选 `Deploy from a branch`
   - Branch 选 `main`，目录选 `/ (root)`，保存
4. 等 1～2 分钟后访问：`https://<你的用户名>.github.io/privacy-policy/`

## 发布前要改的内容

- 把 `index.html` 里的「【联系邮箱待填】」替换成真实可联系到的邮箱。
- 确认「开发者」主体名称与 TapTap 开发者认证主体一致。