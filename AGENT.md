# AGENT.md

## 项目定位

`yuji-fishing` 是纯静态、零依赖、零构建的钓鱼记录与钓点分析工作台。应用入口、样式和脚本都位于 `index.html`，数据保存在浏览器 `localStorage`。

## 目录约定

- `index.html`：唯一入口与完整应用。
- `assets/brand/`：品牌 Logo、标记和应用图标。
- `assets/icons/`：内联图标精灵与鱼种剪影。
- `assets/illus/`：空状态和失败兜底插画。
- `assets/map/`：水域地图素材。
- `assets/photos/`：页面照片及缩略图。
- `screenshots/`：README 使用的产品截图。
- 临时文件、审阅稿、原始素材和构建产物不得进入仓库。

## 修改规则

- 保持零依赖、零网络请求；如必须新增外部能力，先更新本文件并验证。
- 优先使用原生 HTML、CSS、JavaScript，遵循现有 390×844 移动端布局。
- 不提交密钥、令牌、个人真实数据或浏览器生成的数据文件。
- 不删除既有素材或历史文件，除非任务明确要求。

## 验证与发布

- 本地使用 `python -m http.server 8000`，确认首页、导航、图片、筛选和 `localStorage` 功能正常。
- GitHub 仓库：`ablink123/yuji-fishing`。
- Netlify 使用静态站点部署，无构建命令，发布目录为仓库根目录。
- 自定义域名：`3004.03110357.xyz`。
