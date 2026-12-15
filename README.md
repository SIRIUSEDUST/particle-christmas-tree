# 粒子圣诞树

一个单文件、可离线打开的圣诞粒子互动网页模板。把照片、信件、名字和音乐换成你自己的，导出成品发给想送的人——对方点开就能玩，不用装任何东西。

> A single-file, offline-capable interactive Christmas particle page template. Swap in your own photos, letter, name and music, export a finished copy, and send it to someone special.

![单文件](https://img.shields.io/badge/单文件-HTML-blue) ![离线可用](https://img.shields.io/badge/离线-可打开-green) ![手势交互](https://img.shields.io/badge/交互-手势%20%2F%20触摸%20%2F%20键盘-orange)

### ▶️ [在线预览 Live Demo](https://siriusedust.github.io/particle-christmas-tree/)

![粒子圣诞树主场景](assets/hero-particle-christmas-tree.png)

| 花环雪晶驯鹿雪橇 | 照片文字星环环绕 |
| --- | --- |
| ![花环雪晶驯鹿雪橇场景](assets/scene-wreath-sleigh.jpg) | ![照片周围文字星环环绕](assets/photo-text-ring.jpg) |

| 填写内容 · 配色主题 · 图片粒子 | 星环文案 · 编辑信件 · 背景音乐 |
| --- | --- |
| ![设置：填写内容、配色主题、图片粒子与照片数量](assets/settings-content-color-image-particle.png) | ![设置：照片星环文案、编辑信件与背景音乐](assets/settings-photo-ring-letter-music.png) |

## ✨ 特色

### 1. 上传图片，生成粒子效果
- 在设置里上传任意一张图片，粒子会自动识别采样图片的颜色与轮廓，拼成这张图的粒子画面
- 比手势 **2**（或键盘 2）进入图片粒子模式，粒子带景深浮雕与轮廓发光
- 没上传时有占位提示；图片保存在本机，导出成品时会烘焙进文件

### 2. 信件展示
- 信件内容可编辑：第一行称呼、空行分段、最后一行署名，行草书法字呈现
- 再比一次 **1**：照片依次展开 → 信件全文一次展现 → 结尾页（名字、相识日期、天数数字跳动增长）
- 星云里点亮与天数相同数量的金星，一天一颗

### 3. 图片周围文字星环环绕
- 每张照片展开时，周围有一圈文字星环环绕转动，文字可逐张编辑
- 照片最多 **50 张**，树上只挂最重要的几张（最多 5 张，小尺寸轻微模糊，留白不密集），其余在展开序列中一一出现
- 照片与粒子星星礼物盒吊在树上，有钟摆物理效果，旋转时甩动滞后

### 4. 可自定义音乐
- 默认八音盒背景音乐，可换成本地音频文件（离线可用）或音乐直链
- 播放 / 暂停 / 音量可调，右上角一键静音

### 5. 可自定义配色
- 五套配色主题一键切换：星月夜蓝金 / 圣诞红绿 / 粉紫星云 / 冰蓝极光 / 蜜桃落日
- 粒子、背景星屑、日月星辰图案、照片框整页同步换色

### 6. 手势与场景
- 四种粒子场景：圣诞树 / 图片粒子 / 空间星云 / 花环雪晶驯鹿雪橇
- 摄像头手势：比 1–4 切换场景、比心许愿下流星雨加祝福、双手缩放
- 无摄像头兜底：双击切换、长按流星雨、键盘 1–4、拖动旋转带惯性、双指/滚轮缩放
- 背景星屑放大缩小密度恒定、铺满界面，点缀太阳、弯月、北斗七星、仙后座、土星

### 7. 单文件离线，导出成品
- Three.js 内嵌，一个 HTML 文件断网也能打开，不用装任何东西
- 填好名字、照片、信件、音乐、配色后，一键导出自包含成品 HTML，发给对方离线打开就是填好的版本

## 🎮 怎么玩

| 操作 | 效果 |
| --- | --- |
| 比 1 / 键盘 1 | 圣诞树凝聚 |
| 比 2 / 键盘 2 | 图片粒子（需先在设置里上传图片） |
| 比 3 / 键盘 3 | 空间星云（粒子环绕镜头） |
| 比 4 / 键盘 4 | 花环 + 雪晶 + 驯鹿雪橇 |
| 再比一次 1 | 依次展开照片 → 信件 → 结尾页 |
| 比心（双手或单手手指爱心） | 流星雨 + 祝福文字 |
| 长按屏幕 | 流星雨（无摄像头兜底） |
| 双击 | 切换场景（无摄像头兜底） |
| 拖动 / 双指捏合 / 滚轮 | 旋转 / 缩放 |

打开页面头几秒有操作引导，之后自动淡出。

## 🚀 快速开始

### 直接打开（本地）

下载 `index.html`，用浏览器打开即可。Three.js 与手势识别模型（MediaPipe Hands）都已内嵌在文件里，**断网也能打开、手势识别也不用联网**（文件因此约 13MB，首次打开手势模型解压需稍等）。

### 部署到 GitHub Pages

1. 把 `index.html` 放到仓库根目录（或 `docs/` 目录）
2. 仓库 **Settings → Pages**，Source 选对应分支与目录，保存
3. 等一两分钟，用生成的 `https://<用户名>.github.io/<仓库名>/` 链接打开

> ⚠️ 手势识别需要 **HTTPS + 摄像头权限**，GitHub Pages 正好满足；直接双击本地文件（`file://`）时摄像头不可用，请用双击/长按/键盘兜底操作。

## 🛠 自定义（做成你的礼物）

点右上角「设置」，全部在页面里改，不用动代码：

- **名字 / 相识日期 / 天数**：填好保存，结尾页与星云金星数即时更新
- **照片**：数量 1–50 张，逐张换图、编辑环绕文字、勾选「挂树上（重要，最多 5 张）」
- **图片粒子**：上传一张图作为比 2 场景的粒子拼图
- **信件**：第一行称呼、空行分段、最后一行署名
- **配色主题**：五套色卡一键切换
- **背景音乐**：选本地音频（离线可用，刷新需重选）或填音乐直链（刷新保留）

改动保存在本机浏览器（localStorage），刷新不丢。填好后点 **「导出填好的成品」**，得到一个自包含 HTML：照片、信件、名字、配色、图片粒子都会烘焙进文件，发给对方离线打开即是成品。本地选的音乐烘焙不了，导出时会提醒，对方那边是默认八音盒；想带音乐请用音乐直链。

进阶用户也可以直接改源码顶部的模板填写区（`TEMPLATE_NAME / TEMPLATE_DATE / TEMPLATE_DAYS / TEMPLATE_MUSIC_URL`、星环文案、信件等）。

## 🔒 隐私说明

- 模板**不含任何私人内容**：没有名字、真实照片和信件，只有占位位子
- 你填的照片、信件、设置只存在**你自己浏览器的 localStorage** 里，不上传任何服务器
- 摄像头画面只在本机做手势识别，不录制、不上传
- 导出成品是本地生成的文件，发给谁由你决定；注意成品里包含你填的全部内容，公开部署（如公开仓库的 GitHub Pages）等于公开信件与照片，私人礼物请用文件私下发送

## ⚠️ 已知限制

- 手势模型已内嵌、零网络加载；摄像头仍需浏览器授权（HTTPS 页面最稳妥）。识别不可用时双击/长按/键盘兜底照常
- 50 张照片都换成自己的图时，localStorage 容量有限，超出部分刷新后需重新选（导出成品不受影响）
- 内嵌书法字库为子集，新填的文字可能走系统楷体回退显示
- 手机竖屏下横图的图片粒子会偏小，横过手机更完整

## 🧰 技术

- 单文件 HTML，Three.js r128 内嵌（MIT 许可，含版权头）
- MediaPipe Hands 手势识别（21 个手部关键点，几何判定数字与比心）
- Canvas 2D + WebGL 粒子，细颗粒、高密度、低透明度叠加

## 📄 许可

本项目采用 [MIT 许可](LICENSE)，Copyright © 2026 Alex Iean。内嵌的 Three.js 遵循 MIT 许可；手势识别使用 MediaPipe（Apache-2.0）。

---

*English summary: Particle Christmas Tree — a single-file interactive Christmas particle page. Four gesture-switchable scenes (tree / image-particles / nebula / wreath & sleigh), up to 50 photos with editable orbiting captions, an editable letter, five color themes, custom music, and one-click export of a self-contained offline HTML gift. Open `index.html` directly, or deploy via GitHub Pages (HTTPS required for camera gestures).*
