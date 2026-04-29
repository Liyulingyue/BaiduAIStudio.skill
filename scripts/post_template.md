# AIStudio 文章模板

> **注意：这是参考结构，不是固定框架。请根据项目特点灵活调整。**
> 核心原则：内容优先，形式服务于内容。

---

## 基础结构（几乎所有文章都需要）

```
# {{project_name}}：{{one_sentence_description}}

## 摘要与提示
- {{core_value_1}}
- {{core_value_2}}
- 快速开始：{{quick_start_command}}

## 快速开始

### 环境准备
{{environment_requirements}}

### 运行与构建
{{build_instructions}}

## 技术栈

| 层级 | 技术选型 |
|------|---------|
{{#each tech_stack}}
| {{this.layer}} | {{this.tech}} |
{{/each}}

---

> 💡 **提示**: 本文由 AI 辅助生成，可根据实际情况调整细节后发布。
> 源码地址：{{repo_url}}
```

---

## 可选章节（按需组合）

### 选项 A：功能展示型（适合 Web 应用）

```
## 功能演示

{{demo_screenshot_or_gif}}

### 核心功能一：{{feature_1_name}}
{{feature_1_description}}

### 核心功能二：{{feature_2_name}}
{{feature_2_description}}
```

### 选项 B：源码解读型（适合库/框架）

**注意：长代码必须分层解释，不要一次性贴大段代码。**

```
## 技术实现要点

### {{module_1_name}}
{{module_1_description}}

> 来源: `{{file_path}}:{{line_start}}-{{line_end}}`

```{{language}}
{{actual_code_from_project}}  # 控制在 20-30 行以内
```

{{解释代码的设计思路和关键点}}

### {{module_2_name}}
{{module_2_description}}

> 来源: `{{file_path}}:{{line_start}}-{{line_end}}`

```{{language}}
{{actual_code_from_project}}
```
```

### 选项 C：对比分析型（适合有竞品的项目）

**注意：对比维度必须精准，不要对比功能范围差异很大的项目。**

```
## 与同类项目对比

| 特性 | {{project_name}} | 竞品A | 竞品B |
|------|-----------------|-------|-------|
{{#each comparison_items}}
| {{this.feature}} | {{this.project}} | {{this.competitor_a}} | {{this.competitor_b}} |
{{/each}}

### 为什么选择 {{project_name}}？
{{advantages_description}}
```

### 选项 D：场景应用型（适合工具类项目）

**注意：每个场景必须附带代码示例，不能只有一句话描述。**

```
## 典型应用场景

### 场景一：{{scenario_1_title}}
{{scenario_1_description}}

```{{language}}
{{scenario_1_code_example}}
```

### 场景二：{{scenario_2_title}}
{{scenario_2_description}}

```{{language}}
{{scenario_2_code_example}}
```
```

### 选项 E：架构设计型（适合复杂系统）

```
## 架构设计

{{architecture_diagram_or_description}}

### 核心设计决策
{{design_decisions}}

### 扩展机制
{{extension_mechanism}}
```

### 选项 F：项目故事型（适合有迭代历史的项目）

```
## 项目演进

### v{{version_1}}：{{milestone_1}}
{{milestone_1_description}}

### v{{version_2}}：{{milestone_2}}
{{milestone_2_description}}

### 未来规划
{{future_plans}}
```

### 选项 G：返回值说明型（适合库/API 类项目）

**对于库/API 类项目，这是必要的章节。**

```
## 返回值说明

{{function_or_method_name}} 返回一个包含以下字段的字典：

| 字段 | 类型 | 说明 |
|------|------|------|
| {{field_1}} | {{type_1}} | {{description_1}} |
| {{field_2}} | {{type_2}} | {{description_2}} |

### 成功情况

```python
{
    "data": {...},      # 解析后的数据
    "reasoning": "...", # 模型的思考过程
    "error": None       # 无错误
}
```

### 失败情况

```python
{
    "data": None,
    "reasoning": "...",
    "error": "JSON parse error: ..."  # 错误信息
}
```
```

---

## 项目类型推荐组合

| 项目类型 | 推荐章节组合 |
|---------|-------------|
| **Web 应用** | 基础结构 + 功能展示(A) + 场景应用(D) |
| **Python 库** | 基础结构 + 源码解读(B) + 返回值说明(G) + 对比分析(C) |
| **CLI 工具** | 基础结构 + 场景应用(D) + 源码解读(B) |
| **框架/基座** | 基础结构 + 架构设计(E) + 源码解读(B) |
| **数据处理** | 基础结构 + 场景应用(D) + 对比分析(C) |
| **迭代项目** | 基础结构 + 项目故事(F) + 功能展示(A) |

---

## 代码引用规范

- **必须使用真实代码**，禁止编造伪代码
- 标注来源：`> 来源: \`path/to/file.py:行号范围\``
- 保持代码原样，不要修改变量名或简化逻辑
- 如需解释，在代码前添加说明
- **长代码分层解释**：超过 30 行的代码应拆分为多个小片段，逐层解释
- **示例值说明**：代码中的示例值应使用真实值（如 `"张三"`），或明确标注类型占位符（如 `# string 类型`）

---

## 对比分析规范

当需要与同类项目对比时：
- 对比维度必须精准，选择用户真正关心的功能点
- 不要对比功能范围差异很大的项目（如轻量级库 vs 重型框架）
- 对比表格应突出自身优势，但不要贬低竞品
- 可以从以下维度选择：
  - 依赖大小/学习成本
  - 特定功能支持度
  - 性能表现
  - 社区活跃度

---

## 完整示例（Python 库类项目）

```markdown
# OpenAIJsonWrapper：让 LLM 输出结构化 JSON 变得简单可靠

## 摘要与提示
- 轻量级 OpenAI 响应解析封装，自动注入 System Prompt 并解析 JSON
- 支持 DeepSeek 思考链分离、健壮的容错解析
- 快速开始：`pip install -e .` 后 `from OpenAIJsonWrapper import OpenAIJsonWrapper`

## 快速开始

### 环境准备
```bash
pip install -e .
```

### 基础用法

```python
from openai import OpenAI
from OpenAIJsonWrapper import OpenAIJsonWrapper

client = OpenAI(api_key="sk-...", base_url="...")

# 定义目标 JSON 结构（示例值，实际类型为 dict）
target_structure = {
    "user_info": {
        "name": "张三",      # string 类型
        "age": 18,           # int 类型
        "hobbies": ["篮球"]  # list[str] 类型
    },
    "summary": "用户简介"    # string 类型
}

wrapper = OpenAIJsonWrapper(client, model="gpt-4", target_structure=target_structure)
messages = [{"role": "user", "content": "你好，我是小明，今年 18 岁，喜欢打篮球。"}]

result = wrapper.chat(messages)
```

### 返回值说明

`wrapper.chat()` 返回一个字典：

| 字段 | 类型 | 说明 |
|------|------|------|
| reasoning | str | 模型的思考过程/正文内容 |
| data | dict/None | 解析后的 JSON 数据 |
| error | str/None | 错误信息，成功时为 None |
| raw_content | str | 模型原始输出 |
| response_id | str | API 响应 ID |

成功情况：
```python
{
    "reasoning": "让我分析用户信息...",
    "data": {"user_info": {"name": "小明", "age": 18, "hobbies": ["篮球"]}, "summary": "..."},
    "error": None,
    "raw_content": "```json\n{...}\n```",
    "response_id": "chatcmpl-xxx"
}
```

失败情况：
```python
{
    "reasoning": "...",
    "data": None,
    "error": "JSON parse error: Expecting property name enclosed in double quotes",
    "raw_content": "...",
    "response_id": "chatcmpl-xxx"
}
```

## 技术实现要点

### 健壮的 JSON 解析

这是整个库的核心，采用三层解析策略：

**第一层：处理 DeepSeek 思考链标记**

> 来源: `OpenAIJsonWrapper/wrapper.py:74-79`

```python
think_end_marker = "</think>"
if think_end_marker in text:
    parts = text.split(think_end_marker)
    text = parts[-1].strip()
```

**第二层：正则匹配 Markdown JSON 块**

> 来源: `OpenAIJsonWrapper/wrapper.py:81-99`

```python
md_pattern = r"```json\s*([\s\S]*?)\s*```"
match = re.search(md_pattern, text)
if match:
    inner = match.group(1).strip()
    reasoning = text[:match.start()].strip()
    try:
        parsed = json.loads(inner)
        return reasoning, parsed, None
    except Exception:
        # 修复尾随逗号等常见错误
        cleaned = re.sub(r',\s*([\]}])', r'\1', inner)
        parsed = json.loads(cleaned)
        return reasoning, parsed, None
```

**第三层：回退提取最后一个 JSON 对象**

> 来源: `OpenAIJsonWrapper/wrapper.py:101-115`

```python
for opener, closer in (("[", "]"), ("{", "}")):
    idx = text.rfind(opener)
    if idx != -1:
        cand = text[idx:].strip()
        last_closer = cand.rfind(closer)
        if last_closer != -1:
            cand = cand[:last_closer+1]
        try:
            parsed = json.loads(cand)
            reasoning = text[:idx].strip()
            return reasoning, parsed, None
        except Exception:
            continue
```

## 典型应用场景

### 场景一：从非结构化文本提取用户信息

```python
from openai import OpenAI
from OpenAIJsonWrapper import OpenAIJsonWrapper

client = OpenAI(api_key="sk-...", base_url="...")

target_structure = {
    "name": "姓名",
    "age": 0,
    "email": "邮箱地址"
}

wrapper = OpenAIJsonWrapper(client, model="gpt-4", target_structure=target_structure)
text = "张三，25岁，邮箱是 zhangsan@example.com"
messages = [{"role": "user", "content": f"从以下文本提取信息：{text}"}]

result = wrapper.chat(messages)
print(result["data"])  # {"name": "张三", "age": 25, "email": "zhangsan@example.com"}
```

### 场景二：LLM 工具调用参数提取

```python
target_structure = {
    "tool": "工具名称",
    "parameters": {}
}

wrapper = OpenAIJsonWrapper(client, model="gpt-4", target_structure=target_structure)
messages = [{"role": "user", "content": "帮我查一下北京今天的天气"}]

result = wrapper.chat(messages)
print(result["data"])  # {"tool": "get_weather", "parameters": {"city": "北京", "date": "today"}}
```

## 技术栈

| 层级 | 技术选型 |
|------|---------|
| 核心语言 | Python 3.8+ |
| 依赖 | openai (客户端) |
| 构建工具 | setuptools + wheel |
| 解析方式 | 正则表达式 + JSON 容错 |

## 与同类方案对比

| 特性 | OpenAIJsonWrapper | 直接使用 API |
|------|------------------|-------------|
| 自动 Prompt 构建 | ✅ | ❌ 需手动编写 |
| JSON 容错解析 | ✅ 尾随逗号修复 | ❌ 需自行处理 |
| DeepSeek 兼容 | ✅ | ❌ 需自行处理 |
| 依赖轻量 | ✅ 仅 openai | ✅ |
| 学习成本 | 低 | 低 |

---

> 💡 **提示**: 本文由 AI 辅助生成，可根据实际情况调整细节后发布。
> 源码地址：https://github.com/Liyulingyue/CreativeProjects
```
