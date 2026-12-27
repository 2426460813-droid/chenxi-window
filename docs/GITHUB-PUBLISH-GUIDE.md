# 把「陈曦的窗」放到 GitHub 上（零基础一次性步骤）

这份说明不需要背任何命令。第一次建好房子之后，以后每次推新一期都可以交给工具自动上传。

## 第一步：准备一个 GitHub 账号

1. 打开浏览器，访问 `https://github.com`。
2. 已有账号就点 **Sign in** 登录；没有就点 **Sign up** 用邮箱免费注册一个。

## 第二步：建一个空仓库

1. 登录后，点页面右上角的 **`+`**，选 **New repository**。
2. 填两样东西就行：
   - **Repository name**：`chenxi-window`
   - **可见性**：选 **Public**（公开，别人才能打开网页、点 Watch 订阅）
3. 下面的勾选框（README、.gitignore、license）**全部留空不要勾**，因为本地文件里都已经准备好了。
4. 点绿色的 **Create repository**。

建好后，记下浏览器地址栏里的你的 **GitHub 用户名**（比如 `https://github.com/你的用户名/chenxi-window`）。

## 第三步：上传一次（两种办法任选）

- **办法 A（最省事，只点鼠标）**：在建好的空仓库页面点 **uploading an existing file**，把 `chenxi-window` 文件夹里的内容（记得连同隐藏的 `.nojekyll` 和 `.github` 文件夹）拖进去提交。
- **办法 B（给工具一把“钥匙”，以后都能自动发）**：
  1. 右上角头像 → **Settings** → 最左侧拉到底 **Developer settings** → **Personal access tokens** → **Tokens (classic)** → **Generate new token (classic)**。
  2. 只勾 **`repo`** 和 **`workflow`**，设个有效期，生成后把那串以 `ghp_` 开头的钥匙复制好（**只显示一次，不要发到公开群或公开文章里**）。
  3. 有了仓库地址和钥匙，之后就可以一条命令把本地仓库和每一期更新直接推送到 GitHub。

## 第四步：打开在线网页地址

1. 回到你的 `chenxi-window` 仓库页面，点顶部的 **Settings**。
2. 左侧菜单找到 **Pages**。
3. 在 **Build and deployment → Source** 下拉框里选 **GitHub Actions**。
4. 等大约一分钟，顶部 **Actions** 变绿灯后，你的作品就上线了，网址是：
   `https://你的用户名.github.io/chenxi-window/`

## 第五步：把订阅链接改成你的真实网址

上线后，只需把 `feed.xml` 文件里的 `OWNER` 替换成你的 GitHub 用户名（一共 3 处）再推一次，别人就能用 RSS 阅读器直接订阅「陈曦的窗」了。

## 发布前小安心提示

- 这里面只有纯前端互动作品和干净的文档模板，**不含任何本地路径、账号密钥或私人聊天记录**。
- 如果以后要录抖音或 B 站演示，打开作品后按一下键盘 **`H`**（或点右上角「纯净画面」），界面按钮会收干净，画面特别清爽。
