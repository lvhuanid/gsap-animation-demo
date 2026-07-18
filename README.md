# GSAP 动画演示项目

使用 [GSAP](https://gsap.com/) (GreenSock Animation Platform) 实现的简单动画演示项目。

## 功能特性

本项目演示了 GSAP 核心动画 API 的多种用法：

| 动画效果 | 技术实现 |
|---|---|
| 移动 + 旋转 | `gsap.to()` + `x` + `rotation: 360` + `repeat: -1` + `yoyo` |
| 缩放 + 淡入 | `gsap.from()` + `scale: 0` + `autoAlpha: 0` |
| 弹性效果 | `ease: "elastic.out(1, 0.3)"` 弹性缓动 |
| 交错动画 | `stagger: 0.2` 依次延迟触发 |
| 摇摆效果 | `transformOrigin: "center bottom"` + `rotation` + `sine.inOut` |
| 脉冲效果 | `scale: 1.2` + `autoAlpha: 0.7` |

## 交互功能

- **播放全部动画** - 启动所有循环动画
- **重置** - 恢复初始状态
- **停止动画** - 终止所有动画并重置
- **悬停效果** - 鼠标悬停时放大，离开时恢复

## 快速开始

### 方式一：直接打开

下载 `gsap-animation-demo.html` 文件，用浏览器直接打开即可。

### 方式二：本地服务器

```bash
# 使用 Python 启动本地服务器
python3 -m http.server 8080

# 然后在浏览器访问
# http://localhost:8080/gsap-animation-demo.html
```

## 技术栈

- **GSAP 3.12.5** - JavaScript 动画库
- **原生 HTML/CSS/JavaScript** - 无需构建工具

## GSAP 最佳实践

本项目遵循以下 GSAP 最佳实践：

- ✅ 使用 transform aliases（`x`, `y`, `rotation`, `scale`）而非直接操作 CSS 属性
- ✅ 使用 `autoAlpha` 替代 `opacity`，自动处理 `visibility`
- ✅ 使用 `gsap.defaults()` 统一设置默认参数
- ✅ 避免动画布局密集型属性，保证性能

## 许可证

MIT License
