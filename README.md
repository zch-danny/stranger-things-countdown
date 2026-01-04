# Stranger Things Countdown - 怪奇物语风格新年倒计时

一个模仿 Netflix 热门剧集《怪奇物语》(Stranger Things) 视觉风格的新年倒计时网页。当倒计时结束时，会触发精彩的跨年特效。

## 🎬 效果预览

- 怪奇物语标志性红色霓虹灯风格标题
- 电影胶片颗粒效果和晕影
- 背景图片轮播切换
- Canvas 动画模拟"颠倒世界"粒子效果
- 倒计时结束时的震动和裂隙特效
- "HAPPY NEW YEAR 2026" 跨年祝福

## 📁 项目结构

```
stranger-things-countdown/
├── index.html    # 主页面（包含所有代码：HTML/CSS/JavaScript）
└── README.md     # 项目说明
```

## 🚀 使用方法

1. 直接用浏览器打开 `index.html` 即可查看效果
2. 也可以部署到任何静态网页托管服务

## ⏰ 如何修改倒计时时间

在 `index.html` 文件中找到以下代码（大约在第 556-557 行）：

```javascript
// 设置倒计时目标为当前时间 + 10秒，用于测试
const targetDate = new Date().getTime() + 10000;
```

### 修改为指定日期时间

将上面的代码替换为：

```javascript
// 设置倒计时目标为指定日期时间
// 格式：new Date('年-月-日T时:分:秒')
const targetDate = new Date('2027-01-01T00:00:00').getTime();
```

### 示例

```javascript
// 2027年新年倒计时
const targetDate = new Date('2027-01-01T00:00:00').getTime();

// 2026年圣诞节倒计时
const targetDate = new Date('2026-12-25T00:00:00').getTime();

// 当前时间 + 1小时（测试用）
const targetDate = new Date().getTime() + 3600000;
```

## 🖼️ 如何修改背景图片

背景图片使用 Base64 编码内嵌在 CSS 中。在 `index.html` 文件中找到以下区域（大约在第 116-120 行）：

```css
/* =========================================
   图片资源设置 (在此处替换主角团照片)
   建议使用竖版照片，以获得最佳效果
   ========================================= */
#monster1 { background-image: url('data:image/png;base64,...'); }
```

### 替换方法

1. **准备图片**：建议使用竖版图片，尺寸推荐 1024×1280 或类似比例

2. **转换为 Base64**：
   - 在线工具：https://www.base64-image.de/
   - 或使用命令行：`base64 your-image.png`

3. **替换代码**：找到对应的 `#monster1`、`#monster2`、`#monster3`、`#monster4` 样式，将 `url('data:image/...')` 中的内容替换为新的 Base64 编码

### 示例

```css
#monster1 { 
    background-image: url('data:image/jpeg;base64,/9j/4AAQSkZJRg...'); 
}
```

### 使用外部图片链接（替代方案）

如果不想使用 Base64，也可以直接使用图片 URL：

```css
#monster1 { 
    background-image: url('https://example.com/your-image.jpg'); 
}
```

## 🎨 技术实现

### CSS 特效
- **胶片颗粒**：使用 SVG filter 的 `feTurbulence` 模拟老电影颗粒感
- **晕影效果**：使用 `radial-gradient` 实现边缘暗角
- **霓虹灯文字**：使用 `text-shadow` 和 `-webkit-text-stroke` 实现发光描边
- **闪烁动画**：通过 `@keyframes` 实现文字闪烁效果

### JavaScript 功能
- **倒计时**：实时计算剩余时间，精确到毫秒
- **图片轮播**：每 6 秒自动切换背景图片
- **标题动画**：逐字符动画入场效果
- **跨年特效**：倒计时结束触发屏幕震动、裂隙打开、祝福文字显示

### Canvas 动画
- 模拟"颠倒世界"的漂浮粒子效果
- 粒子具有随机运动和淡入淡出效果

## 📝 自定义修改提示

### 修改年份
在约第 468 行找到：
```html
<div class="finale-sub">2026</div>
```
修改为你想要的年份。

### 修改标题文字
在约第 527-528 行找到：
```javascript
const line1Text = "STRANGER";
const line2Text = "THINGS";
```
可以修改为其他文字（英文大写效果最佳）。

### 修改颜色主题
在约第 10-14 行找到 CSS 变量：
```css
:root {
    --stranger-red: #e70f20;
    --stranger-glow: #ff2a2a;
    --dark-red: #3a0000;
}
```
修改这些颜色值可以改变整体配色。

## 🌐 浏览器兼容性

- Chrome 80+
- Firefox 75+
- Safari 13+
- Edge 80+

## 📄 许可证

MIT License - 可自由使用、修改和分发

## 👨‍💻 作者

ZCH - 2026

---

*Inspired by Netflix's "Stranger Things" | 灵感来自 Netflix《怪奇物语》*
