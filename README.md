# 上禾生物 日文产品站（GitHub Pages 发布包）

用于发布到 GitHub Pages 的静态站点。**无需数据库、无需构建、无需 Jekyll。**

## 文件清单

| 文件 | 说明 |
|---|---|
| `index.html` | 日文首页：公司概要、产品一览、强项、联系方式 |
| `chlorogenic-acid.html` | 绿原酸（クロロゲン酸）产品页 |
| `README.md` | 本文件 |

所有页面均为**自包含 HTML**（CSS 内嵌、无外部依赖、无图片外链），可直接双击打开预览。

## 上线方式一：网页上传（推荐，不需要命令行）

1. 打开 <https://github.com/new>
   - Repository name：`staherb-jp`（任意，建议这个名字）
   - 选 **Public**（GitHub Pages 免费版要求公开仓库）
   - 勾选 **Add a README file**
   - 点 Create repository
2. 进入仓库，点 **Add file → Upload files**
3. 把 `index.html`、`chlorogenic-acid.html` 拖进去，点 **Commit changes**
4. 点仓库顶部 **Settings → Pages**（左侧菜单）
   - Source 选 **Deploy from a branch**
   - Branch 选 **main**，文件夹选 **/ (root)**
   - 点 Save
5. 等约 1 分钟，访问：
   `https://你的用户名.github.io/staherb-jp/`

## 上线方式二：git 命令行

```bash
cd staherb-jp-site
git init
git add .
git commit -m "Initial: Japanese product site"
git branch -M main
git remote add origin https://github.com/你的用户名/staherb-jp.git
git push -u origin main
```
然后在仓库 Settings → Pages 里按上面第 4 步开启。

## 上线前必须做的两件事

1. **替换联系方式**：`index.html` 和 `chlorogenic-acid.html` 里各有一处红色占位
   `貴社のメールアドレスをご記入ください`、`貴社の連絡先をご記入ください`，
   请先替换为真实的邮箱与电话 / WhatsApp / WeChat 再发布。
2. **确认夸大表述**：页面已按日本《薬機法》《景品表示法》处理，
   未写任何功效宣称。后续自行增删内容时请保持这一原则。

## 后续追加产品页

1. 复制 `chlorogenic-acid.html` 另存为新文件名（如 `resveratrol.html`）
2. 修改页面内容
3. 在 `index.html` 的产品卡片区（`class="grid"` 内）再加一张卡片指向新页面
4. 上传覆盖即可，GitHub Pages 会自动更新

## 备注

- 如需绑定自有域名（如 `jp.staherb.com`），在 Settings → Pages → Custom domain 填入，
  并在域名服务商处添加 CNAME 记录指向 `你的用户名.github.io`。
- GitHub Pages 免费HTTPS，默认开启 Enforce HTTPS 即可。
