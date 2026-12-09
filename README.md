# Pan Jian — 学术主页

为 GitHub Pages 准备的静态网站。无需安装 Node.js、Python 依赖或后端服务。

## 文件
- `index.html`：主页全部布局、样式和文字内容
- `assets/profile.jpg`：用户提供的个人照片（缩放为适合网页的尺寸）
- `assets/campus.jpg`：南京信息工程大学逸夫楼校园照片（横幅背景，已缩放；作者 TongDY，CC BY-SA 3.0）
- `.nojekyll`：使 GitHub Pages 直接发布静态文件

## 本地预览
直接双击 `index.html`，也可在本目录运行 `python3 -m http.server 8000` 后打开 localhost:8000。

## GitHub Pages 部署
1. 在 GitHub 账号 panjian-build 下创建名为 panjian-build.github.io 的公开仓库。
2. 将此目录下的文件（包括 assets 目录）上传到仓库根目录。
3. 在仓库 Settings → Pages 中选择 Deploy from a branch，选择 main / (root)，保存。
4. 发布完成后访问 https://panjian-build.github.io/ 。

## 编辑与扩展
- 邮箱为 panjian@nuist.edu.cn，修改时同步更新 Email 文本及 mailto 链接。
- 研究兴趣和教育经历在 index.html 中以独立 section 维护。
- 有可公开的项目、论文、奖励或 CV 后，再添加对应栏目及导航链接。
- 头像替换 assets/profile.jpg；推荐保持 3:4 比例。

注意：网页及公开仓库中的照片和内容将可被所有互联网访问者浏览；公开发布前请检查并确认材料可公开。

## 参考与授权
- 页面风格参考 [Academic Homepage Template](https://github.com/senli1073/academic-homepage-template)，网页代码独立编写。
- 横幅照片：TongDY，[南京信息工程大学逸夫楼.JPG](https://commons.wikimedia.org/wiki/File:南京信息工程大学逸夫楼.JPG)，[CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/)。照片已缩放并在网页裁切显示，照片本身继续适用该许可证。
