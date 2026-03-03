# 🐍 贪吃蛇游戏

一个使用 HTML5 Canvas 和原生 JavaScript 编写的简单贪吃蛇游戏。

## 🎮 在线试玩

直接在浏览器中打开 `index.html` 文件即可开始游戏。

## 🎯 游戏玩法

- 使用 **方向键** (↑ ↓ ← →) 控制蛇的移动
- 吃掉红色食物来增长和得分
- 撞到墙壁或自己的身体会导致游戏结束

## 🚀 本地运行

```bash
# 克隆仓库
git clone https://github.com/pubinfo-bot/snake-game.git

# 进入目录
cd snake-game

# 用浏览器打开游戏
open index.html        # macOS
xdg-open index.html    # Linux
```

或者使用本地服务器：

```bash
# Python 3
python -m http.server 8000

# Node.js
npx serve .
```

然后在浏览器中访问 `http://localhost:8000`

## 📁 项目结构

```
snake-game/
├── index.html    # 游戏主文件（包含 HTML + CSS + JavaScript）
└── README.md     # 项目说明
```

## 🛠 技术栈

- HTML5 Canvas
- 原生 JavaScript (ES6+)
- CSS3

## 📝 特性

- 响应式键盘控制
- 实时得分显示
- 游戏结束检测
- 防止180度掉头（避免自杀）
- 渐变蛇身效果

## 📄 许可证

MIT License
