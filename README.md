# 🔢 进制转换器 (Base Converter)

一个精简、高效的网页版进制转换工具，支持 **2-512 进制** 之间的任意转换。

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

## ✨ 特性

- 🔄 **超宽进制支持**: 2-512 进制
- 🎯 **实时转换**: 输入即转换
- 🎨 **单文件**: 仅需一个 HTML 文件
- 📱 **响应式**: 适配桌面和移动端
- ⚡ **BigInt**: 支持超大数字
- 🌐 **Unicode**: 支持特殊字符、中文、日文等

## 🚀 使用

### 直接打开
```bash
# 双击 index.html 或
open index.html        # macOS
start index.html       # Windows
xdg-open index.html    # Linux
```

### 本地服务器
```bash
python -m http.server 8000
# 访问 http://localhost:8000
```

## 📖 示例

| 源 | 输入 | 目标 | 结果 |
|---|------|-----|------|
| 二进制 | 1000 | 三进制 | 22 |
| 十进制 | 255 | 十六进制 | ff |
| 十六进制 | ff | 二进制 | 11111111 |

## 📊 字符集

| 值 | 字符 |
|---|------|
| 0-9 | 数字 |
| 10-35 | a-z |
| 36-61 | A-Z |
| 62-95 | 特殊字符 |
| 96-221 | 希腊/西里尔字母 |
| 222-511 | 中文/日文/韩文 |

## 📁 项目结构

```
base-converter/
├── index.html    # 主文件 (HTML+CSS+JS)
├── README.md     # 说明文档
├── LICENSE       # MIT 协议
└── .gitignore    # Git 忽略
```

## 🌐 浏览器

- Chrome 90+
- Firefox 90+
- Safari 15+
- Edge 90+

## 📄 协议

MIT License - 详见 [LICENSE](LICENSE)

---

<div align="center">

**⭐ 有帮助请 Star!**

Made with ❤️

</div>
