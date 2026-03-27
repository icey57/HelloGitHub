# 实现说明 (Implementation Notes)

## 项目概述

本项目实现了一个完整的交互式掷骰子程序，支持桌游常用的 COC 和 DND 规则。

## 技术栈

- **HTML5**: 语义化标记，响应式视口设置
- **CSS3**: 现代布局（Flexbox）、动画效果、渐变背景
- **JavaScript (ES6+)**: 类式编程、异步处理、本地存储

## 核心功能实现

### 1. 骰子类型系统

```javascript
class DiceRoller {
    constructor() {
        this.diceType = 'coc';  // 默认 COC
        this.maxValue = 100;     // d100
    }
    
    changeDiceType(type) {
        this.diceType = type;
        this.maxValue = type === 'coc' ? 100 : 20;
    }
}
```

**实现要点：**
- 动态切换最大值
- UI 状态同步
- 结果清空逻辑

### 2. 随机数生成

```javascript
getRandomNumber() {
    return Math.floor(Math.random() * this.maxValue) + 1;
}
```

**特点：**
- 使用标准 `Math.random()`
- 范围：1 到 maxValue（包含）
- 分布均匀

### 3. 动画系统

#### CSS 动画定义
```css
@keyframes rollAnimation {
    0%, 100% { transform: rotate(-5deg) scale(0.95); }
    50% { transform: rotate(5deg) scale(1.05); }
}

.dice-result.rolling {
    animation: rollAnimation 0.1s infinite;
}
```

#### JavaScript 动画控制
```javascript
async animateRoll(finalValue, current, total) {
    const duration = 1000;  // 1秒动画
    const steps = 20;       // 20个步骤
    const stepDuration = duration / steps;
    
    // 添加动画类
    this.diceResult.classList.add('rolling');
    
    // 快速切换随机数
    for (let i = 0; i < steps; i++) {
        this.diceResult.textContent = this.getRandomNumber();
        await this.sleep(stepDuration);
    }
    
    // 显示最终结果
    this.diceResult.classList.remove('rolling');
    this.diceResult.textContent = finalValue;
}
```

**动画流程：**
1. 添加 `rolling` CSS 类
2. 循环显示随机数（20次，每次50ms）
3. 移除动画类
4. 显示最终结果

### 4. 本地存储（偏好保存）

```javascript
// 加载偏好
loadPreferences() {
    const savedSkipAnimation = localStorage.getItem('skipAnimation');
    if (savedSkipAnimation !== null) {
        this.skipAnimation = savedSkipAnimation === 'true';
        this.skipAnimationCheckbox.checked = this.skipAnimation;
    }
}

// 保存偏好
savePreferences() {
    localStorage.setItem('skipAnimation', this.skipAnimation);
}
```

**特点：**
- 自动加载用户偏好
- 实时保存设置变更
- 跨会话持久化

### 5. 多次投掷逻辑

```javascript
async rollMultiple(count) {
    this.resultsSection.classList.remove('hidden');
    
    for (let i = 0; i < count; i++) {
        const result = this.getRandomNumber();
        this.results.push(result);
        
        if (!this.skipAnimation) {
            await this.animateRoll(result, i + 1, count);
            await this.sleep(300);  // 投掷间隔
        }
    }
    
    if (this.skipAnimation) {
        // 跳过动画模式，直接显示所有结果
        this.diceResult.textContent = this.results[this.results.length - 1];
        this.diceLabel.textContent = `完成 ${count} 次投掷`;
    }
    
    this.displayResults();
}
```

**流程：**
1. 显示结果区域
2. 循环执行投掷
3. 根据动画设置选择展示方式
4. 显示结果列表和统计

### 6. 统计计算

```javascript
displayStatistics() {
    const sum = this.results.reduce((a, b) => a + b, 0);
    const average = (sum / this.results.length).toFixed(2);
    const min = Math.min(...this.results);
    const max = Math.max(...this.results);
    
    // 动态生成统计 HTML
    this.statistics.innerHTML = `...`;
}
```

**计算项：**
- **总计**：数组求和
- **平均值**：总和除以数量，保留2位小数
- **最小值**：`Math.min()` 展开数组
- **最大值**：`Math.max()` 展开数组

## UI/UX 设计

### 响应式布局

```css
@media (max-width: 600px) {
    .container { padding: 25px; }
    .dice-result { font-size: 4em; }
    .dice-type-selector { flex-direction: column; }
    .action-buttons { flex-direction: column; }
}
```

**移动端优化：**
- 减小内边距
- 缩小字体
- 按钮垂直排列
- 保持可用性

### 视觉反馈

```css
.btn-primary:hover:not(:disabled) {
    transform: translateY(-2px);
    box-shadow: 0 6px 20px rgba(102, 126, 234, 0.4);
}

.btn-primary:disabled {
    opacity: 0.6;
    cursor: not-allowed;
}
```

**交互状态：**
- 悬停：上移 + 阴影
- 禁用：半透明 + 不可点击光标
- 激活：背景色变化

## 性能优化

1. **CSS 优先动画**：使用 CSS `transform` 和 `animation`，GPU 加速
2. **异步处理**：`async/await` 避免阻塞
3. **事件委托**：集中管理事件监听
4. **DOM 批量更新**：`innerHTML` 一次性插入多个元素

## 可扩展性

### 添加新骰子类型

```javascript
// 在 changeDiceType 方法中添加：
changeDiceType(type) {
    const diceConfig = {
        'coc': 100,
        'dnd': 20,
        'd6': 6,     // 新增：6面骰子
        'd12': 12,   // 新增：12面骰子
    };
    
    this.diceType = type;
    this.maxValue = diceConfig[type];
}
```

### 添加新统计项

```javascript
displayStatistics() {
    // 现有统计...
    
    // 新增：中位数
    const sorted = [...this.results].sort((a, b) => a - b);
    const median = sorted[Math.floor(sorted.length / 2)];
    
    // 添加到 HTML
}
```

## 浏览器兼容性

**最低要求：**
- ES6 支持（`class`, `const`, `let`, `async/await`)
- CSS Grid/Flexbox
- `localStorage` API

**测试通过：**
- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

## 文件结构

```
tools/dice-roller/
├── index.html          # 主应用文件（HTML + CSS + JS）
├── README.md           # 中文文档
├── README_en.md        # 英文文档
├── DEMO.md             # 使用演示
└── IMPLEMENTATION.md   # 实现说明（本文件）
```

## 代码统计

- **总行数**: ~563 行
- **HTML**: ~100 行
- **CSS**: ~250 行
- **JavaScript**: ~213 行

## 开发时间估算

- 需求分析：30 分钟
- UI 设计：1 小时
- 核心功能开发：2 小时
- 动画实现：1 小时
- 测试调试：1 小时
- 文档编写：1 小时
- **总计**: ~6.5 小时

## 测试清单

- [x] COC 骰子投掷（1-100）
- [x] DND 骰子投掷（1-20）
- [x] 单次投掷
- [x] 多次投掷（2-100次）
- [x] 动画效果流畅
- [x] 跳过动画功能
- [x] 动画偏好保存
- [x] 结果列表显示
- [x] 统计信息正确
- [x] 移动端适配
- [x] 按钮禁用状态
- [x] 边界情况处理

## 已知限制

1. **随机性**：使用伪随机数生成器，不适合加密场景
2. **投掷上限**：单次最多 100 次投掷
3. **历史记录**：不保存历史投掷记录
4. **导出功能**：不支持结果导出

## 未来改进方向

1. 添加更多骰子类型（d4, d6, d8, d10, d12）
2. 支持骰子组合（例如：3d6+2）
3. 历史记录功能
4. 结果导出（CSV/JSON）
5. 主题切换（明暗模式）
6. 多语言支持
7. 声音效果
8. PWA 支持（离线使用）

## 贡献指南

欢迎提交 Issue 和 Pull Request！

**开发环境：**
- 无需构建工具
- 直接编辑 HTML 文件
- 在浏览器中测试

**代码规范：**
- 使用 ES6+ 语法
- 保持代码整洁
- 添加必要注释
- 遵循现有风格

---

*最后更新：2024*
