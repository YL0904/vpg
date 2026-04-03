# VPG 项目“有益推动奖励”修改说明

## 1. 修改背景

原始 VPG 项目在强化学习模式下，对 push 动作的即时奖励判断较为简单：

- 只要推动后场景发生明显变化，就给 push 一个即时奖励 `0.5`
- 这个“变化”本质上是由前后深度高度图差异是否超过阈值决定的

这种设计存在一个问题：

- 场景发生变化，并不一定代表这次推动真的有利于后续抓取
- 例如，物体虽然被推动了，但仍然纠缠、堆叠或更难抓取，此时仍会得到奖励

因此，本次修改的目标是：

- 将 push 的即时奖励从“只看是否发生变化”
- 改为“判断该次推动是否对抓取更有帮助”

本次修改后的思想可概括为：

> 只有当推动使场景变得更分散、空隙更大、抓取条件更好时，才给 agent push 奖励。


## 2. 修改后的总体思路

修改后的奖励机制保留了原始项目中的未来回报部分，只改变了 push 的即时奖励计算方式。

原始强化学习目标可写为：

```text
expected_reward = current_reward + discount * future_reward
```

其中：

- `future_reward` 仍然保持原项目做法，不做修改
- `grasp` 的即时奖励仍然保持成功抓取给 `1.0`
- `push` 的即时奖励不再仅由 `change_detected` 决定

新的 push 即时奖励逻辑为：

```text
if push_reward_mode == "helpful":
    如果发生推动变化 且 helpful_push_score >= threshold:
        current_reward = 0.5
    否则:
        current_reward = 0
```

也就是说：

- 如果推了但没有明显改变场景，不奖励
- 如果推了并改变了场景，但这种改变对抓取没有帮助，也不奖励
- 只有“有益推动”才奖励


## 3. 有益推动分数的定义

本次修改新增了一个 `helpful_push_score`，用于评估当前 push 是否提升了后续抓取条件。

该分数基于推动前后的深度高度图计算，主要考虑 3 个方面：

### 3.1 物体分离度提升 `separation_gain`

思路：

- 将深度高度图转为占据图
- 对占据区域做连通域分析
- 提取各个物体区域的质心
- 计算每个物体到最近邻物体的距离
- 如果推动后平均最近邻距离变大，说明物体更分散

对应含义：

- 物体之间更疏散，互相遮挡更少
- 更有利于机械爪插入和单独抓取

### 3.2 抓取空隙提升 `clearance_gain`

思路：

- 先得到物体的占据区域
- 在物体周围定义一个“抓取安全边距”
- 通过距离变换统计可用空闲区域比例

如果推动后空闲区域比例增大，说明：

- 物体周围出现了更多抓取间隙
- 机械爪更容易接近目标

### 3.3 连通域数量提升 `component_gain`

思路：

- 如果原本黏连在一起的物体被推动后分成更多独立区域
- 那么可以视为推动改善了场景结构

该项用于补充反映：

- 从团簇状态被推散的效果


## 4. 分数计算公式

本次代码中将三项增益线性组合：

```text
helpfulness_score = 0.4 * separation_gain
                  + 0.4 * clearance_gain
                  + 0.2 * component_gain
```

说明：

- `separation_gain` 权重为 `0.4`
- `clearance_gain` 权重为 `0.4`
- `component_gain` 权重为 `0.2`

这样设计的原因是：

- 物体分散程度和抓取空隙更直接影响抓取成功率
- 连通域数量变化是辅助指标，因此权重较低


## 5. 实际代码修改位置

本次修改是在备份项目中完成，备份目录为：

```text
/home/nrrr/visual-pushing-grasping-helpful-push
```

### 5.1 `utils.py`

新增了以下函数：

- `_filter_small_components(...)`
- `get_scene_push_metrics(...)`
- `get_push_helpfulness(...)`

作用：

- 从深度高度图中提取占据区域
- 计算场景分离度、抓取空隙、连通域数量
- 输出 `helpful_push_score`

核心文件位置：

- `/home/nrrr/visual-pushing-grasping-helpful-push/utils.py`


### 5.2 `main.py`

主要修改内容：

- 新增 helpful push 相关参数读取
- 在训练循环中，根据推动前后深度高度图计算 `helpful_push_score`
- 将 `helpful_push_score` 传入奖励函数
- 新增日志 `helpful-push-score.log.txt`
- 在 `push_reward_mode == "helpful"` 时，用“是否有益”替代原来的“是否有变化”来更新 push 的 `no_change_count`

核心作用：

- 训练时不再只看推后是否变化
- 而是看推后是否更有利于抓取

核心文件位置：

- `/home/nrrr/visual-pushing-grasping-helpful-push/main.py`


### 5.3 `trainer.py`

主要修改内容：

- `Trainer` 增加了两个参数：
  - `push_reward_mode`
  - `helpful_push_threshold`
- `get_label_value(...)` 增加了 `helpful_push_score`
- push 的即时奖励逻辑改为支持两种模式：
  - `change`
  - `helpful`

在 `helpful` 模式下：

- 只有当 `helpful_push_score >= helpful_push_threshold` 时
- push 才能获得 `0.5` 的即时奖励

核心文件位置：

- `/home/nrrr/visual-pushing-grasping-helpful-push/trainer.py`


## 6. 新增参数说明

本次新增参数如下：

### `--push_reward_mode`

可选值：

- `change`
- `helpful`

含义：

- `change`：保持原始逻辑，只要推后有变化就奖励
- `helpful`：采用本次改进逻辑，只有有益推动才奖励

默认值：

```text
helpful
```


### `--helpful_push_threshold`

含义：

- 判定某次推动是否“足够有益”的阈值

默认值：

```text
0.05
```


### `--helpful_push_depth_threshold`

含义：

- 深度高度图中，超过该高度才视为物体区域

默认值：

```text
0.01
```


### `--helpful_push_min_area`

含义：

- 连通域最小面积，小于该值的区域视为噪声并忽略

默认值：

```text
50
```


### `--helpful_push_clearance`

含义：

- 用于估计抓取空隙的安全边距，单位为米

默认值：

```text
0.04
```


## 7. 新旧方法对比

### 原始方法

push 即时奖励判定方式：

```text
只要场景发生变化 -> 给奖励
```

优点：

- 实现简单
- 容易稳定运行

缺点：

- 容易把“无意义变化”也当成有效推动


### 改进后方法

push 即时奖励判定方式：

```text
只有当推动后更利于抓取 -> 才给奖励
```

优点：

- 奖励信号更符合任务目标
- 能抑制无效推动
- 更适合作为毕业设计中的改进点

可能的缺点：

- 阈值需要调试
- 在部分场景下，启发式指标未必完全等价于真实可抓取性


## 8. 适合毕业设计论文的表述方式

你在论文中可以将本次改进概括为：

```text
针对原始 VPG 方法中 push 动作即时奖励仅依赖场景变化、无法区分有效推动与无效推动的问题，
本文设计了一种基于场景结构变化的有益推动判别机制。
该机制通过比较推动前后深度高度图中的物体分离度、抓取空隙和连通域数量变化，
构造 push helpfulness score，并仅对有助于后续抓取的推动给予奖励。
```

这样写有几个优点：

- 明确指出原方法的问题
- 强调你的创新点是“奖励机制改进”
- 容易设计对比实验


## 9. 后续实验建议

为了让毕业设计结果更完整，建议至少做以下 3 组对比实验：

### 实验 1：原始奖励

```text
push_reward_mode = change
```

目的：

- 作为基线方法


### 实验 2：无 push 即时奖励

即不强调 push 的即时奖励，只依赖未来奖励。

目的：

- 验证即时奖励本身的必要性


### 实验 3：本文改进方法

```text
push_reward_mode = helpful
```

目的：

- 验证“有益推动奖励”是否优于原始变化奖励


建议统计指标：

- 抓取成功率
- 每轮清空场景所需动作数
- 每次成功抓取前平均推动次数
- 无效推动比例


## 10. 当前版本说明

当前代码版本已经完成：

- 有益推动分数计算
- push 奖励逻辑替换
- 参数化控制
- 日志记录支持
- 代码语法检查

当前更适合做：

- 第一版实验验证
- 阈值调参
- 后续论文撰写

如果后续还要继续完善，可以考虑：

- 将 `helpfulness_score` 从二值奖励改为连续奖励
- 直接结合 grasp Q 值提升量做奖励
- 增加可视化分析脚本，画出 helpful score 曲线

