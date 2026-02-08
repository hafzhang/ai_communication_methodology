# 调试模式 | Debugging Pattern

> 系统化地诊断问题、定位根因、提供解决方案

## 适用场景

- 代码报错和 Bug 修复
- 性能问题排查
- 意外行为分析
- 生产问题诊断

---

## 核心思维模型

**鱼骨图分析**：从人、机、料、法、环多维度分析问题根因

---

## Prompt 模板

### 标准版

```markdown
# 问题诊断

## 问题描述
[描述问题现象]

## 环境信息
- 操作系统：[OS/版本]
- 语言/框架：[语言/版本, 框架/版本]
- 数据库：[数据库/版本]
- 其他相关：[依赖、工具等]

## 错误信息
[粘贴完整的错误信息/堆栈跟踪]

## 相关代码
[粘贴相关代码片段]

## 复现步骤
1. [步骤 1]
2. [步骤 2]
3. [步骤 3]
→ [问题出现]

## 已尝试方案
1. [方案 1 及其结果]
2. [方案 2 及其结果]

# 请你
1. **分析可能原因**：用鱼骨图（人机料法环）分析
2. **诊断步骤**：提供系统化的调试步骤
3. **验证方法**：如何确认根因
4. **解决方案**：给出具体的修复代码
5. **预防措施**：如何避免类似问题

请按步骤输出，每一步说明目的。
```

---

### 精简版（快速诊断）

```markdown
代码报错了，帮我诊断：

## 错误信息
[粘贴错误]

## 代码
[粘贴代码]

请：
1. 说明错误原因
2. 给出修复方案
3. 解释为什么会出现这个错误
```

---

### 深度版（复杂问题）

```markdown
# 深度问题诊断

## 问题背景
[详细的项目背景和业务场景]

## 问题现象
- 期望行为：[应该发生什么]
- 实际行为：[实际发生了什么]
- 差异：[具体差异]
- 频率：[每次/偶尔/特定条件]

## 环境上下文
```bash
# 系统信息
[uname -a 输出]

# 依赖版本
[pip list / npm list 等]

# 配置
[相关配置文件]
```

## 错误日志
[完整的错误日志，包括堆栈跟踪]

## 相关代码
[完整的代码文件或关键片段]

## 时序/流程图
如果问题涉及多个组件，请描述：
```
用户请求 → [组件1] → [组件2] → [组件3]
```
在 [组件2] 出现问题

## 已尝试的调试
1. [方案1]：[操作] → [结果]
2. [方案2]：[操作] → [结果]
3. [方案3]：[操作] → [结果]

## 疑问点
1. [疑问1]
2. [疑问2]

# 请进行系统化分析
1. **根因分析**：使用 5Why 法找到根本原因
2. **假设验证**：列出可能假设，提供验证方法
3. **解决方案**：多个备选方案，对比优劣
4. **测试建议**：如何验证修复有效
5. **回归测试**：需要测试的其他场景
```

---

## 使用示例

### 示例 1：API 报错

```markdown
# API 报错诊断

## 问题
API 调用返回 500 错误

## 错误信息
```
Internal Server Error
Traceback (most recent call last):
  File "/app/api.py", line 45, in get_user
    user = User.query.get(user_id)
AttributeError: 'Query' object has no attribute 'get'
```

## 代码
```python
@app.route('/user/<int:user_id>')
def get_user(user_id):
    user = User.query.get(user_id)
    if user:
        return jsonify(user.to_dict())
    return jsonify({'error': 'Not found'}), 404
```

## 环境
- Python 3.10
- Flask 2.3
- SQLAlchemy 2.0

## 问题分析
1. 为什么会报这个错？
2. 正确的写法是什么？
3. SQLAlchemy 2.0 有什么 breaking changes？
```

---

### 示例 2：性能问题

```markdown
# 性能问题诊断

## 问题
用户列表页加载很慢，约 5 秒

## 代码
```python
@app.route('/users')
def user_list():
    users = User.query.all()
    result = []
    for user in users:
        user_data = {
            'id': user.id,
            'name': user.name,
            'email': user.email,
            'order_count': len(user.orders),
            'total_spent': sum(o.amount for o in user.orders)
        }
        result.append(user_data)
    return jsonify(result)
```

## 数据规模
- 用户数：10,000
- 每用户平均订单：20 个

## 请分析
1. 性能瓶颈在哪里？
2. 为什么这么慢？
3. 如何优化？
4. 优化后预期性能提升多少？
```

---

### 示例 3：间歇性问题

```markdown
# 间歇性 Bug 诊断

## 问题
支付功能偶尔失败，约 10% 的订单

## 现象
- 大部分支付成功
- 偶尔返回"支付失败"
- 失败后重试通常成功
- 没有明显规律

## 代码
```python
def process_payment(order):
    try:
        payment = PaymentGateway.charge(
            amount=order.amount,
            card=order.payment_method
        )
        if payment.status == 'success':
            order.status = 'paid'
            order.save()
        else:
            order.status = 'failed'
            order.save()
    except Exception as e:
        log.error(f"Payment failed: {e}")
        order.status = 'failed'
        order.save()
```

## 环境
- 使用第三方支付网关
- 网络可能不稳定
- 高并发场景

## 请分析
1. 可能的原因有哪些？
2. 如何定位根本原因？
3. 需要添加什么日志？
4. 如何提高稳定性？
```

---

## 变体和调整

### 变体 1：崩溃分析

```markdown
程序崩溃了，请分析：

## 崩溃信息
[core dump / 崩溃日志]

## 崩溃现场
[内存信息、寄存器状态等]

## 代码
[相关代码]

请分析：
1. 崩溃原因
2. 是空指针、越界、还是其他？
3. 如何修复
4. 如何添加保护措施
```

### 变体 2：并发问题

```markdown
# 并发问题诊断

## 问题描述
在并发场景下出现数据不一致

## 场景
多个用户同时操作同一资源

## 代码
[涉及并发的代码]

## 并发级别
- 预期并发：[数量]
- 实际并发：[数量]

请分析：
1. 存在什么并发问题？
2. 是竞态条件、死锁、还是其他？
3. 如何解决？
4. 推荐的并发控制方案
```

### 变体 3：内存泄漏

```markdown
# 内存泄漏诊断

## 问题
程序运行一段时间后内存占用持续增长

## 观察数据
- 启动时内存：200MB
- 运行 1 小时后：2GB
- 运行 4 小时后：8GB

## 代码
[可疑的代码片段]

## 请分析
1. 可能的泄漏点在哪里？
2. 如何确认是泄漏？
3. 使用什么工具定位？
4. 如何修复？
```

---

## 调试检查清单

在发送调试请求前，准备：

### 基本信息
- [ ] 完整的错误信息/堆栈跟踪
- [ ] 环境信息（OS、语言版本、依赖版本）
- [ ] 相关代码

### 上下文信息
- [ ] 问题如何复现
- [ ] 期望行为 vs 实际行为
- [ ] 问题出现的频率/条件

### 调试历史
- [ ] 已尝试的方案和结果
- [ ] 相关的日志
- [ ] 是否是最近引入的问题

---

## 相关模式

- [代码审查模式](./code-review-pattern.md) - 预防问题
- [架构设计模式](./architecture-design.md) - 架构层面的问题
