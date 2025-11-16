# 关于我页面 - 配图推荐

通过 Chrome DevTools MCP 访问 Unsplash，为"关于我"页面精选了以下配图建议。

## 推荐图片

### 1. 设计工作台 - iMac 色彩设计
**图片链接**: https://unsplash.com/photos/silver-imac-displaying-color-gradient-_x335IZXxfc
**下载链接**: https://unsplash.com/photos/_x335IZXxfc/download
**特点**:
- 展示设计工具界面和色彩方案
- 简约的工作环境，有绿植装饰
- 非常适合交互设计师的形象
- 浏览量: 23,837,465
- 下载量: 319,217

### 2. UX 设计团队协作
**搜索关键词**: ux design
**特点**:
- 展示设计师工作场景
- 线框图和原型设计
- 体现团队协作精神

### 3. AI 编程相关
**搜索关键词**: ai programming
**特点**:
- AI 图标和编程界面
- 多屏幕工作环境
- 体现 AI 编程爱好

## 使用建议

### 主要配图区域
1. **个人简介卡片背景**: 使用简约的设计工作台图片
2. **兴趣爱好区块**: 使用 AI 编程相关的视觉元素
3. **工作展示**: 使用 UX 设计流程图片

### 配色方案
根据选中的图片，建议使用：
- 主色调：蓝色、绿色（呼应 Google 风格）
- 辅助色：白色、浅灰色
- 点缀色：彩色渐变（设计工具色板）

## 图片下载方式

所有 Unsplash 图片都是免费使用的（Unsplash License），可以：
1. 点击 "Download free" 按钮直接下载
2. 选择不同尺寸（Small, Medium, Large, Original）
3. 无需注册即可下载

## 实现建议

### 方案 1: 直接使用 Unsplash CDN
```html
<img src="https://images.unsplash.com/photo-1558655146-d09347e92766?w=800&auto=format&fit=crop&q=60" 
     alt="设计工作台">
```

### 方案 2: 下载后本地使用
1. 下载图片到项目的 `images/` 文件夹
2. 优化图片大小（推荐使用 WebP 格式）
3. 在 HTML 中引用本地路径

### 方案 3: 背景图片
```css
.profile-section {
    background-image: url('https://images.unsplash.com/photo-1558655146-d09347e92766');
    background-size: cover;
    background-position: center;
}
```

## 其他推荐图片类别

1. **创意工作空间**: 展示设计师的工作环境
2. **手绘草图**: 体现设计思维过程
3. **数字设备**: MacBook、iPad、设计工具
4. **色彩样本**: 调色板、色卡
5. **团队协作**: 白板讨论、头脑风暴

## 注意事项

- 确保图片与文字内容有良好的对比度
- 移动端需要优化图片加载速度
- 考虑使用懒加载提升性能
- 添加适当的 alt 文本提升可访问性
