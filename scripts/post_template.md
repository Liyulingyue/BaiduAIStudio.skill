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

```
## 技术实现要点

### {{module_1_name}}
{{module_1_description}}

> 来源: `{{file_path}}:{{line_start}}-{{line_end}}`

```{{language}}
{{actual_code_from_project}}
```

### {{module_2_name}}
{{module_2_description}}

> 来源: `{{file_path}}:{{line_start}}-{{line_end}}`

```{{language}}
{{actual_code_from_project}}
```
```

### 选项 C：对比分析型（适合有竞品的项目）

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

```
## 典型应用场景

### 场景一：{{scenario_1_title}}
{{scenario_1_description}}

```bash
{{scenario_1_example}}
```

### 场景二：{{scenario_2_title}}
{{scenario_2_description}}

```bash
{{scenario_2_example}}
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

---

## 项目类型推荐组合

| 项目类型 | 推荐章节组合 |
|---------|-------------|
| **Web 应用** | 基础结构 + 功能展示(A) + 场景应用(D) |
| **Python 库** | 基础结构 + 源码解读(B) + 对比分析(C) |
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

---

## 完整示例（框架/基座类项目）

```markdown
# FileStation：极简高性能的现代文件管理系统基座

## 摘要与提示
- 开箱即用的 Web 网盘，更是可嵌入的文件管理器基座
- NAS 友好架构，支持可插拔存储驱动
- 快速开始：后端 `cd backend && pip install -r requirements.txt && python run.py`

## 架构设计

┌─────────────────────────────────────────┐
│            Frontend (React)             │
├─────────────────────────────────────────┤
│            Backend (FastAPI)             │
├─────────────────────────────────────────┤
│         Storage Driver Interface        │
├──────────────────┬──────────────────────┤
│    PathDriver    │    CASDriver         │
├──────────────────┴──────────────────────┤
│          Physical Storage               │
└─────────────────────────────────────────┘

## 技术实现要点

### 存储驱动抽象

> 来源: `backend/app/storage/base.py:4-33`

```python
from abc import ABC, abstractmethod
from typing import List, Dict, Any, Optional

class StorageDriver(ABC):
    @abstractmethod
    def save_file(self, content: bytes, relative_path: str) -> str:
        """Saves file content and returns the physical path or identifier."""
        pass

    @abstractmethod
    def list_contents(self, prefix: str) -> Dict[str, Any]:
        """Lists folders and files under a prefix."""
        pass
```

### 策略模式初始化

> 来源: `backend/app/manager.py:6-10`

```python
if settings.STORAGE_MODE == "cas":
    storage_manager = CASStorageDriver()
else:
    storage_manager = PathStorageDriver()
```

## 快速开始

### 环境准备
- Python 3.8+
- Node.js 16+

### 运行与构建

```bash
# 后端
cd backend && pip install -r requirements.txt && python run.py

# 前端
cd frontend && npm install && npm run dev
```

## 技术栈

| 层级 | 技术选型 |
|------|---------|
| 后端框架 | FastAPI |
| 前端框架 | React + TailwindCSS |
| 数据库 | SQLite |
| 存储策略 | 可插拔驱动系统 |

---

> 💡 **提示**: 本文由 AI 辅助生成，可根据实际情况调整细节后发布。
> 源码地址：https://github.com/xxx/FileStation
```
