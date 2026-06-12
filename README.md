# 📱 移动端表情包生成器

一个基于 **纯前端 + Cordova** 构建的移动端表情包生成器 Web App，同时兼容网页端和移动设备。

---

## ✨ 功能

### 1. 图片获取
- 支持摄像头拍照
- 支持从本地相册选择图片
- 自动缩放图片到合适尺寸

### 2. 表情包模板
- 提供 8~10 个常用表情包模板（惊呆了、无语、赞、点赞、emo了等）
- 网格布局展示，点击即可应用

### 3. 文字编辑
- 输入自定义文字内容
- 调整字体大小（20px–50px）
- 选择文字颜色（白色、黑色、红色等基础色彩）
- 添加文字描边效果
- 拖拽移动文字位置

### 4. 贴纸功能
- 常用 emoji 表情贴纸（😂🤣😭😍🤔 等 5~10 个）
- 装饰贴纸（星星 ⭐、爱心 ❤️、箭头 ➡️ 等）
- 支持拖拽移动和简单缩放

### 5. 保存导出
- 将编辑后的表情包导出为图片
- 支持下载保存到本地

---

## 🎨 界面布局

| 页面 | 内容 |
|------|------|
| 主页 | 拍照按钮、选择图片按钮 |
| 编辑页 | 顶部工具栏 + 中央画布 + 底部功能区 |

- 移动端优先设计，大按钮适配手机屏幕
- 实时预览效果，一键保存

---

## 🛠️ 技术栈

| 技术 | 用途 |
|------|------|
| HTML5 / CSS3 / JavaScript | 前端交互与界面 |
| Canvas | 图片合成、编辑与导出 |
| Cordova | 调用系统原生功能（相机、相册、文件保存） |

---

## 🚀 运行说明

### 开发环境要求

- [Node.js](https://nodejs.org/) (>= 12.x)
- [Cordova CLI](https://cordova.apache.org/docs/en/latest/guide/cli/)

```bash
npm install -g cordova
```

### 在浏览器中运行（开发调试）

```bash
# 添加浏览器平台
cordova platform add browser

# 启动开发服务器
cordova run browser
```

### 在移动设备上运行

```bash
# 添加 Android 平台
cordova platform add android

# 构建并运行
cordova run android
```

> 如需 iOS 支持，在 macOS 上添加 iOS 平台：
> ```bash
> cordova platform add ios
> cordova run ios
> ```

---

## 📁 项目结构

```
├── www/                # 前端源代码
│   ├── index.html
│   ├── css/
│   └── js/
├── platforms/          # Cordova 平台目录（自动生成）
├── plugins/            # Cordova 插件目录
├── config.xml          # Cordova 项目配置
└── package.json
```

---

## 📄 许可

本项目仅供学习交流使用。
