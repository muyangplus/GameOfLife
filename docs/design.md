# 代码设计

## 文件结构

```text
GameOfLife.sln            Visual Studio 解决方案
GameOfLife/
├── Activity.cpp          程序入口
├── userAction.h/.cpp     控制台菜单和模式选择
└── GameOfLife.h/.cpp     网格参数、演化规则、绘图和鼠标处理
```

## 运行流程

```mermaid
flowchart TD
    A[main：创建空网格] --> B[userAction::init：显示菜单]
    B -->|1| C[random_mode：随机填充]
    B -->|2| D[edit_mode：鼠标画图]
    B -->|其他| B
    C --> E[run：逐代演化]
    D -->|中键| E
    E -->|中键| F[closegraph：关闭窗口]
```

## 数据

网格是 `main` 里的 `bool map[ROWS][COLS]`，`true` 表示活细胞，以参数形式传给各个函数。

下标是 `map[行][列]`，对应屏幕的 `map[y / SPACE][x / SPACE]`。`drawRect(x, y, flag)` 的参数顺序是先列后行。

## 核心函数

`GameOfLife` 和 `userAction` 的成员函数都是静态函数。

| 函数 | 作用 |
| --- | --- |
| `userAction::init` | 读取菜单选择，打开窗口并进入对应模式 |
| `userAction::menu` | 输出菜单 |
| `GameOfLife::init` | 按 `COLS * SPACE`、`ROWS * SPACE` 创建窗口 |
| `GameOfLife::random_mode` | 用 `rand() % 2` 填充网格 |
| `GameOfLife::edit_mode` | 绘制网格，循环处理鼠标，按中键结束 |
| `GameOfLife::run` | 演化主循环 |
| `GameOfLife::getLives` | 统计一个格子周围 8 格的活细胞数 |
| `GameOfLife::lifeWeekChange` | 计算下一代 |
| `GameOfLife::uploadMap` | 重绘整个网格 |
| `GameOfLife::drawRect` | 绘制一个格子 |
| `GameOfLife::editMap` | 等待并处理一条鼠标消息，按下中键时返回 1 |

## 演化

`run(times, sleep, map)` 每次循环：

1. `sleep` 不为 0 时等待相应毫秒数；为 0 时等待中键。
2. 调用 `editMap` 处理一条鼠标消息，返回 1 就退出循环。
3. 调用 `lifeWeekChange` 计算下一代。
4. 调用 `uploadMap` 重绘。

`times` 为 -1 时一直循环。

`lifeWeekChange` 把结果先写入临时数组 `temp`，全部算完再复制回 `map`，保证同一代的格子都根据上一代的状态计算。

`getLives` 统计以当前格子为中心的 3 × 3 区域，再减去格子自身；区域超出网格的部分会被截掉。
