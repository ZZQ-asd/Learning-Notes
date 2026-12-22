---
tags: [Python/课程笔记]
---

# 第六阶段 03 API 与 Agent 基础

[课程总览](../../00%20课程总览.md) · [Python 目录](00%20Python%20目录.md)

[直接看动手实验](#动手实验) · [试做变式](#换个条件)

**序列化**　把内存中的对象写成便于传递或保存的表示。这里采用 JSON 文本，接收者要按同样的约定还原。

## 入门 · 谁提出请求，谁实际执行工具？

API 约定两个程序怎样交换信息。模型可以提出操作建议，宿主程序检查建议并决定是否调用工具，工具读取数据并返回结果。JSON 是文本表示，解析后才得到能按键访问的 Python 对象。

读 `{"tool":"lookup","id":"S2"}`。先确认最外层是字典，再核对工具名与编号类型，最后才查表。返回 `{"score":0}` 表示确有记录。若返回无记录，应把这个事实传回，不能补造分数。

## 动手实验

### 一条请求从字典变成文本，再怎样返回

先把模型和网络都拿掉。发送端只能交出文本，接收端需要能用键取值的对象。用一次序列化与反序列化弄清两端收到的类型。

```python
import json
request = {"tool": "lookup", "id": "007"}
wire = json.dumps(request)
received = json.loads(wire)
print(type(wire).__name__, type(received).__name__)
print(received["id"])
records = {"007": 0}
for key in ["007", "008"]:
    value = records.get(key)
    print("无记录" if value is None else value)
```

> [!example]- 先预测，再展开核对输出
> ```text
> str dict
> 007
> 0
> 无记录
> ```

1. dumps 把字典编码为 JSON 字符串，loads 解析字符串。字符串只能按位置取字符，想用 id 取字段，先确认解析后的对象确实为字典。

2. 编号是文本，007 与 7 可能标识不同对象。保留原样有助于查询。get 在键不存在时默认返回 None，而已有记录可以恰好是 0。

3. 把这段过程接入工具调用时，应把请求、执行结果和最终回复分开记录。若工具结果为 0，最终回答却说没有成绩，就可以把排查范围缩小到结果解释阶段。

### 换个条件

若记录中允许用 None 表示已登记但尚未评分，get 还能区分所有状态吗？

> [!example]- 查看思路
> 默认 get 无法区分缺键和键值恰好为 None。先用 `key in records` 判断是否登记，存在后再判断值是否为 None。现在可区分无记录、待评分、已有分数三种状态。

## 代码与执行过程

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

## 进阶 · JSON 解析成功，是否说明请求一定可执行？

> [!success]- 展开推理与答案
> `[]` 是合法 JSON，却没有所需字段。即使格式和类型正确，也要核对调用者是否有权查询目标记录。下面的离线样例只演示虚构数据上的参数校验，不包含真实身份认证。

相关章节　[第四阶段 01 文件与异常](第四阶段%2001%20文件与异常.md)

---

[← 第六阶段 02 PyTorch 与自动求导](第六阶段%2002%20PyTorch%20与自动求导.md) · [目录](00%20Python%20目录.md) · [90 Python 综合实验 →](90%20Python%20综合实验.md)
