---
tags: [Python/课程笔记]
---

# 第六阶段 03 API 与 Agent 基础

[课程总览](../../00%20课程总览.md) · [Python 目录](00%20Python%20目录.md)

程序调用模型时通常发送结构化请求，收到文本或工具调用建议。工具由宿主程序执行。先离线模拟一次“查成绩并回答”，这样可以单独检查参数校验和返回值。

```python
import json

def lookup(student_id):
    return {"S1": 80, "S2": 0}.get(student_id)

def dispatch(raw):
    try:
        request = json.loads(raw)
    except json.JSONDecodeError:
        return {"error": "格式错误"}
    if not isinstance(request, dict) or request.get("tool") != "lookup":
        return {"error": "未知工具"}
    sid = request.get("id")
    if not isinstance(sid, str):
        return {"error": "编号类型错误"}
    score = lookup(sid)
    return {"score": score} if score is not None else {"error": "无记录"}

assert dispatch('{"tool":"lookup","id":"S2"}') == {"score": 0}
assert "error" in dispatch("[]")
assert "error" in dispatch('{"tool":"other"}')
```

## 接入模型时保留哪些边界

- **请求**　HTTP 客户端按服务约定发送 JSON，设置超时。密钥从环境变量读取，笔记和仓库中只放虚构数据。
- **响应**　先检查 HTTP 状态，再解析 JSON 和字段。鉴权失败检查配置，限流或临时故障才考虑有限重试，避免重复执行有副作用的操作。
- **工具循环**　把用户问题交给模型，收到工具名和参数后由程序检查，执行获准操作，再把结果交给模型组织答案。收到最终答案或达到步数上限就停止。
- **评估**　给每个测试样本写清预期工具、参数和答复。分别统计工具选择正确率和最终答案正确率。上例只模拟执行层，没有联网调用模型。

**练习**　查询不存在的编号和返回零分时，回复应有何不同？

> [!success]- 核对
> `S2` 有记录，回复 0 分。`S3` 无记录，不能猜测分数。用 `if score` 会混淆这两种情形。

---

[← 第六阶段 02 PyTorch 与自动求导](第六阶段%2002%20PyTorch%20与自动求导.md) · [目录](00%20Python%20目录.md) · [90 Python 综合实验 →](90%20Python%20综合实验.md)
