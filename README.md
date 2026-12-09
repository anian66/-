# 玻璃收纳盒 (SillyTavern 原生 Git 扩展版 v2.2.5)

本包已将「玻璃收纳盒 v2.2.5」转换为 SillyTavern 原生第三方扩展，具备 `loading_order: 0` 最高加载优先级与模块顶层 0ms 同步预隐藏能力，彻底消除刷新酒馆初始化期间的悬浮窗露头闪烁。

## 安装方式（二选一）

### 方式一：上传到 GitHub 后通过酒馆 Git 链接安装（推荐）
1. 在 GitHub 新建一个公开仓库，将压缩包内的 `manifest.json`、`index.js`、`README.md` 上传到仓库根目录。
2. 打开 SillyTavern → 顶部 **扩展（Extensions）** → **安装扩展（Install extension）**，粘贴你的 GitHub 仓库链接并安装。

### 方式二：本地手动放入扩展目录
1. 解压本压缩包，将文件夹放入 SillyTavern 目录下的：
   `data/default-user/extensions/glass-storage-box/`（或旧版的 `public/scripts/extensions/third-party/glass-storage-box/`）
2. 刷新 SillyTavern 即可生效。

## 重要提醒
- **请先在酒馆助手（JS-Slash-Runner）中关闭或删除旧版「玻璃收纳盒」全局脚本**，避免重复加载。
- 本扩展沿用原有的 `localStorage` 键名（`st_glass_storage_box_v4`），原有外观设置、文件夹分类与已收纳名单会自动保留。
- 首次切换后，如发现某些悬浮窗尚未写入当前设备记忆，可点击面板右上角「↻ 刷新扫描」或开启「自动抓取新悬浮窗」。
