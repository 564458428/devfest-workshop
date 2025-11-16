# Chrome DevTools MCP 使用指南

## 当前状态
- 本地服务器运行在: http://localhost:8000
- 网站已在浏览器中打开
- Chrome DevTools MCP Server 正在运行

## 可用的 DevTools MCP 功能

### 1. 页面导航和管理
```
- list_pages: 列出所有打开的页面
- navigate_page: 导航到指定 URL
- new_page: 打开新页面
- close_page: 关闭页面
- select_page: 选择要操作的页面
```

### 2. 页面快照和截图
```
- take_snapshot: 获取页面的文本快照（基于可访问性树）
- take_screenshot: 截取页面或元素的屏幕截图
```

### 3. 交互操作
```
- click: 点击元素
- fill: 填写表单
- hover: 悬停在元素上
- press_key: 按键操作
- drag: 拖拽元素
```

### 4. 调试功能
```
- list_console_messages: 查看控制台消息
- list_network_requests: 查看网络请求
- evaluate_script: 执行 JavaScript 代码
```

### 5. 性能分析
```
- performance_start_trace: 开始性能追踪
- performance_stop_trace: 停止性能追踪
- performance_analyze_insight: 分析性能洞察
```

## 使用示例

### 检查你的网站
1. 获取页面快照查看结构
2. 检查控制台是否有错误
3. 查看网络请求加载情况
4. 测试页面交互（点击导航链接）
5. 截图保存页面效果

### 性能优化
1. 开始性能追踪
2. 重新加载页面
3. 停止追踪并分析结果
4. 查看 Core Web Vitals 指标

## 下一步
由于当前 MCP 服务器已经有浏览器实例在运行，你可以：
1. 在 Kiro 的 MCP Server 视图中重新连接服务器
2. 或者关闭现有的浏览器实例后重新开始
3. 使用命令面板搜索 "MCP" 来管理服务器
