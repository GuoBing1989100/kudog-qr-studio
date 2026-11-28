<p align="center">
  <img src="https://img.shields.io/badge/Kudog-QR_Studio-06b6d4?style=for-the-badge&logo=qrcode&logoColor=white" alt="Kudog QR Studio" />
  <br/>
  <strong>一个用起来顺手的二维码工作台：边改边看，改完就能印。</strong>
  <br/>
  <sub>无需注册 · 无占位水印 · 无追踪 · 全程本地生成</sub>
</p>

<p align="center">
  <a href="https://qr.148668.xyz">
    <img src="https://img.shields.io/badge/🔗_在线使用-06b6d4?style=for-the-badge" alt="Live Demo" />
  </a>
  &nbsp;
  <img src="https://img.shields.io/badge/license-MIT-22c55e?style=for-the-badge" alt="License" />
  &nbsp;
  <img src="https://img.shields.io/badge/authored_by-Kudog-8b5cf6?style=for-the-badge" alt="Author" />
  &nbsp;
  <img src="https://img.shields.io/badge/dependencies-CDN_only-a78bfa?style=for-the-badge" alt="Dependencies" />
</p>

---

## 这是什么

**Kudog QR Studio** 是一个完全跑在浏览器里的二维码设计与扫码工具 —— 单个 HTML 文件，零后端、零构建。

这一版由 **Kudog** 重做了信息架构与交互：把「填表 → 往下滚 → 找预览 → 找下载」的老流程，改成 **左侧编辑、右侧常驻预览** 的工作台。左边输一个字，右边的码立刻变；配色、Logo、边框一改就所见即所得，下载按钮始终贴在预览下面，不用再翻页找。

11 种内容类型（含 🇲🇾 DuitNow）、ChromaCode 图片融合码、内置扫码器与 EMV 解析、PNG/SVG 导出、可印刷 —— 这些能力原样保留并做了打磨。

---

## 这一版做了什么（相对上游）

### 交互：从「表单」到「工作台」
| 老版本 | 现在 |
| --- | --- |
| 单列窄容器，预览区在页面最底部 | 桌面双栏：左编辑 / 右预览，预览栏 **sticky 常驻** |
| 没有内容时预览区直接消失，看不出发生了什么 | **空状态占位** + 一键「填入示例」，首屏就有真实产物 |
| 下载按钮在折叠线以下，改完还要往下滚 | 下载 / 复制 / 自检 / 分享固定在预览正下方 |
| 切语言、换配色容易丢设置 | 配色、纠错、模板、描边、类型 **自动记忆**（localStorage） |
| 刷新即清空，回头再改要重填 | 每种类型 **记住上次填写的内容**（草稿），刷新回来接着改 |
| 无历史，做完的码想找回来得重做 | **最近生成** 侧栏：缩略图 + 一点还原配色与内容 |
| 空表单直接甩红色报错 | 未输入时保持安静，只在实际填错时提示 |

### 顺手的新功能
- **扫码自检**：不离开页面，直接用 jsQR 像手机摄像头一样读一遍当前画布，告诉你「能不能扫、内容对不对、耗时多少」。印前最后一道保险。
- **复制图片**：一键把 PNG 放进剪贴板，直接粘进微信 / 飞书 / 文档；浏览器不支持时自动降级为下载。
- **打印尺寸提示**：实时算 300dpi 下的实际厘米数（`512px ≈ 4.3cm`），选分辨率不再靠猜。
- **友好文件名**：导出为 `kudog-qr-wifi-20261128.png`，而不是 `qr-code(1).png`。
- **颜色可用性**：色块 + HEX 双输入联动，预设一点即用，低对比度仍然告警。
- **示例填充 / 清空**：每种类型都有贴近真实场景的样例（WiFi 咖啡店、vCard、DuitNow 收款…）。
- **快捷键**：`⌘/Ctrl + S` 直接存 PNG，`Alt + 1/2/3` 切换标准 / ChromaCode / 扫码。
- **移动端吸底操作条**：手机上滑到任何位置，底部都有「缩略码 + 扫码自检 + 下载」，不用滚回顶部。
- **URL 智能补全**：输入 `kudog.dev` 自动补成 `https://kudog.dev`。

### 视觉
- 重新梳理的信息层级：`① 内容` / `② 样式` 分步标题，配色与导出不再混在一起。
- 类型切换从纯文字胶囊 → 带图标的紧凑控件；模式切换 → 分段控件。
- 预览卡带状态灯与徽章（等待输入 / 可扫描 ✓ / 对比度偏低），一眼知道当前码能不能用。
- 头部收敛为「品牌 + 本地处理徽章 + 语言 / 主题」，去掉首屏约 100px 的空白浪费。
- 窄屏下预览自动置顶、历史记录下沉，输入区紧跟其后。

> 原有能力全部保留：11 种类型、ChromaCode、DuitNow EMV 生成与解析、Logo 叠加、8 套节日模板、描边 / 外框 / 反色、2048px 导出、SVG、分享、深浅主题、彩蛋。

### 界面预览

![桌面双栏工作台](screenshots/preview-desktop.png)

![移动端：预览置顶 + 吸底操作条](screenshots/preview-mobile.png)

---

## 功能清单

### 标准模式
- **11 种内容**：URL、文本、WiFi、Email、电话、SMS、WhatsApp、位置、日程、vCard、🇲🇾 DuitNow
- **实时预览**：输入即生成，无需「生成」按钮
- **配色**：前景 / 背景、7 组预设、HEX 输入、对比度告警
- **中心 Logo**：上传任意图片，自动留出纠错空间
- **描边 / 外框 / 反色**：可调静区宽度，适配印刷与深色场景
- **节日模板**：圣诞、万圣、新年、复活节、情人、圣帕特里克、生日
- **WiFi 凭据直出**：SSID / 密码 / 加密方式可选择性烧进导出图
- **原始编码串**：`mailto:`、`tel:`、`geo:`、`WIFI:` 等原文可见可复制
- **180+ 国家区号**：带国旗的拨号前缀下拉
- **分辨率**：256 / 512 / 1024 / 2048px，附 300dpi 实际尺寸
- **导出**：PNG、SVG（矢量，可无限放大印刷）、复制图片、系统分享

### 🇲🇾 DuitNow QR 生成
- 按 [PayNet QR Spec v1.5](https://docs.developer.paynet.my/docs/duitNow-QR/integration/QR-generation-specification/merchant-presented-mode/qr-data-object) 构建 EMV 字符串
- 70 家收单机构 / 银行 / 电子钱包下拉
- CRC-16（ISO/IEC 13239）自动计算，对照 PayNet 官方 4 个样例校验
- 官方粉色框 + “MALAYSIA NATIONAL QR” 横幅
- 静态（11）/ 动态（12）切换、25+ MCC 类目、附加数据字段

> ⚠️ 生成的码格式与 CRC 正确，但**不能真正收款** —— Merchant/QR ID 必须是由收单行在 PayNet 注册的真实 ID。适合开发者调试 EMV 解析或学习 DuitNow 结构。参考 [natsu90 的研究](https://github.com/natsu90/emvqr/issues/1)。

### ChromaCode
- 图片融合马赛克码：把品牌图织进码点里，仍然可扫
- 自动抓取站点 favicon / 上传图片 / 图片 URL 三种来源
- 5 个版本对比（7 / 10 / 13 / 15 / 18）
- 高级调节：点形状、暗点范围、ghost 强度与阈值、纠错等级、输出尺寸
- 自动调参 + 主色提取

### 扫码器
- 摄像头 / 图片 / 剪贴板粘贴三种输入
- DuitNow EMV 逐字段解析：收单机构、CRC 校验、MCC、货币、小费与便利费、商户渠道、语言模板、SHA-256 完整性
- 70 家收单机构反查、JomPAY 识别
- 一键「重新生成干净 QR」，可选贴纸 / 桌卡 / 柜台 / 海报 / A4 打印尺寸
- 二维码安全分析：可疑链接、开放 WiFi、加密地址、支付码提示

### 通用
- 深色 / 浅色主题（持久化）
- 移动端优先的响应式布局
- 单文件应用：一个 `index.html`，无框架、无 node_modules
- 全程本地处理，数据不上传
- 控制台彩蛋（👀 自己去看）

---

## 快速开始

### 直接用
打开 **[qr.148668.xyz](https://qr.148668.xyz)**。

### 本地运行
```bash
git clone https://github.com/aixmbcom/QRstudio.git
cd QRstudio
python3 -m http.server 8080
# 打开 http://localhost:8080
```
无需安装依赖、无需构建。直接双击 `index.html` 也能跑（CDN 需要联网）。

```
QRstudio/
├── index.html      ← 主站（英文，内置 5 语言切换）
├── zh.html / ja.html / ko.html / ru.html   ← 各语言 SEO 页面（同一套代码，强制语言）
├── worker.js       ← Cloudflare Worker：ChromaCode favicon 代理（可选）
├── blog/           ← 静态文章页（多语言）
└── LICENSE
```

### 部署到 GitHub Pages
1. Fork 本仓库
2. **Settings → Pages**
3. Source 选 `main` 分支、`/ (root)`
4. 保存后即可通过 `https://<你的用户名>.github.io/QRstudio` 访问
5. 自有域名：GitHub Pages 设置里填域名，Cloudflare 侧 CNAME 指向 `guobing1989100.github.io`，代理状态关掉（仅 DNS）

---

## 技术说明

- **零依赖架构**，只有两个 CDN 脚本：
  - `qrcode-generator@1.4.4` —— 生成
  - `jsqr@1.4.0` —— 解码（切到扫码页或点「扫码自检」时才加载）
- **字体** 走 Google Fonts（DM Sans + JetBrains Mono），`media="print"` 异步加载，不阻塞首屏。
- **i18n** 内置 en / zh / ru / ja / ko 五套字典，通过 `?lang=`、`localStorage` 或浏览器语言自动选择。
- **状态** 全部落 `localStorage`：`kd.qr.settings`（样式）、`kd.qr.drafts`（草稿）、`kd.qr.hist`（历史）。
- **可维护性**：这一版把原先压成一行的源码重新格式化，CSS 与 JS 分区注释，方便二次开发。

---

## 致谢与许可

- 本项目基于 **deadboy18** 的 [qr-studio](https://github.com/deadboy18/qr-studio)（原名 **QR StarCode**，MIT）重构与再设计；原始版权声明完整保留在 [LICENSE](./LICENSE) 中。
- DuitNow / EMV 相关研究参考：[natsu90](https://github.com/natsu90/emvqr)、[PayNet QR Spec v1.5](https://docs.developer.paynet.my/docs/duitNow-QR/integration/QR-generation-specification/merchant-presented-mode/qr-data-object)。
- 交互重设计、前端实现与维护：**Kudog**。

MIT License © 2025 deadboy18 · © 2026 Kudog

---

<p align="center">
  <sub>Built with care by Kudog — 如果你也用得上，欢迎 Star ⭐</sub>
</p>
