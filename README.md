# 💊 药匣子 MedBox AI

> 智能药品识别与用药指导系统 - 让用药更安全、更简单

[![Node.js](https://img.shields.io/badge/Node.js-18+-green.svg)](https://nodejs.org/)
[![Express](https://img.shields.io/badge/Express-5.2.1-blue.svg)](https://expressjs.com/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## ✨ 功能特性

| 功能 | 描述 |
|------|------|
| 📸 **智能识别** | 上传药品说明书图片，AI 自动识别药品信息 |
| 🤖 **AI 分析** | 基于 Kimi AI 生成通俗易懂的用药指导 |
| 🔊 **语音播报** | 支持 TTS 语音合成，用药提醒更贴心 |
| 💬 **智能问答** | 支持追问药品相关问题，专业药师在线解答 |
| 📱 **响应式设计** | 适配各种设备，随时随地查看用药信息 |

## 🚀 快速开始

### 环境要求

- Node.js >= 18.0.0
- npm >= 9.0.0

### 安装步骤

1. **克隆仓库**

```bash
git clone https://github.com/yourusername/medbox-ai.git
cd medbox-ai
```

2. **安装依赖**

```bash
npm install
```

3. **配置环境变量（可选）**

创建 `.env` 文件：

```env
KIMI_API_KEY=your_kimi_api_key
PORT=3000
```

4. **启动服务**

```bash
npm start
```

5. **访问应用**

打开浏览器访问 http://localhost:3000

## 📖 使用指南

### 1. 上传药品图片

点击上传区域或拖拽药品说明书图片到页面，支持 JPG、PNG 格式。

### 2. 查看识别结果

系统自动识别药品名称、适应症、用法用量、禁忌等信息。

### 3. 阅读用药指导

AI 生成通俗易懂的用药说明，包含：
- 💡 这药是治什么的？
- 📅 怎么吃？
- ⚠️ 重要提醒
- 😟 可能的不适

### 4. 语音播报

点击语音按钮，听取用药指导语音播报。

### 5. 智能问答

有任何用药问题，直接在对话框中提问，AI 药师为您解答。

## 🏗️ 项目结构

```
medbox-ai/
├── public/                 # 静态文件
│   └── index.html         # 前端页面
├── uploads/               # 上传文件目录
├── server.js              # 后端服务
├── package.json           # 项目配置
├── .gitignore            # Git 忽略配置
└── README.md             # 项目说明
```

## 🔧 技术栈

- **后端**: Node.js + Express 5.2.1
- **AI 服务**: Kimi AI (Moonshot)
- **文件上传**: Multer
- **语音合成**: Edge-TTS
- **跨域支持**: CORS

## 📝 API 文档

### 健康检查

```http
GET /api/health
```

### 图片分析

```http
POST /api/analyze
Content-Type: multipart/form-data

image: <file>
```

### 语音合成

```http
POST /api/tts
Content-Type: application/json

{
  "text": "要合成的文本",
  "voice": "zh-CN-XiaoxiaoNeural"
}
```

### 智能问答

```http
POST /api/ask
Content-Type: application/json

{
  "question": "孕妇可以吃这个药吗？",
  "context": "药品上下文信息"
}
```

## ⚠️ 免责声明

本项目仅供参考学习，**不能替代专业医疗建议**。用药前请务必：

- 仔细阅读药品说明书
- 咨询专业医生或药师
- 遵医嘱用药

## 🤝 贡献指南

欢迎提交 Issue 和 Pull Request！

1. Fork 本仓库
2. 创建特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 打开 Pull Request

## 📄 许可证

本项目基于 [MIT](LICENSE) 许可证开源。

## 🙏 致谢

- [Kimi AI](https://www.moonshot.cn/) - 提供智能识别与分析能力
- [Express](https://expressjs.com/) - Web 应用框架
- [Edge-TTS](https://github.com/rany2/edge-tts) - 语音合成服务

---

<p align="center">
  💊 让用药更安全，让生活更健康
</p>
