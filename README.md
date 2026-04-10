# test-logic Skill

> 通用测试Agent - 支持项目级和文件级测试生成

## 简介

test-logic 是一个智能测试生成 Skill，通过分析项目结构和代码特征，自动生成测试用例。

**两种模式**：
- **项目模式**：分析整个项目，生成智能测试策略
- **文件模式**：为单个文件生成测试用例

## 安装

### OpenCode
```bash
mkdir -p ~/.agents/skills/test-logic/
cp -r * ~/.agents/skills/test-logic/
```

### Claude Code
```bash
mkdir -p ~/.claude/skills/test-logic/
cp -r * ~/.claude/skills/test-logic/
```

## 使用方法

### 自然语言触发

```
# 文件模式 - 测试单个文件
测试 src/utils.py
为 UserProfile.tsx 生成测试
测试这个文件的登录函数

# 项目模式 - 测试整个项目
测试众生界
测试 my-api 项目
运行回归测试
```

### CLI 使用

```bash
# 项目模式
python skill_runner.py /path/to/project
python skill_runner.py . --no-execute   # 仅分析不执行

# 文件模式
python skill_runner.py src/utils.py
python skill_runner.py src/api/users.ts --test-type unit
python skill_runner.py src/components/Button.java --output tests/custom/
```

## 功能特性

### 项目模式

| 功能 | 说明 |
|------|------|
| 项目扫描 | 自动扫描项目结构、文件分布 |
| 语言检测 | 自动识别 Python/JS/TS/Java/Go |
| AI模式识别 | 检测 6 种 AI 编程模式 |
| 依赖分析 | 分析模块间依赖关系 |
| 重要性评估 | 评估模块关键程度 |
| 智能策略 | 根据重要性生成差异化测试 |

### 文件模式

| 功能 | 说明 |
|------|------|
| 文件分析 | 提取函数、类、导入 |
| 测试生成 | 自动生成单元测试 |
| 多语言支持 | 5 种语言模板 |
| 覆盖率预估 | 预估测试覆盖率 |

## AI 模式检测

项目模式自动检测以下 AI 编程模式：

1. **Multi-Agent 协作** - 多 Agent 系统
2. **Skill 调用模式** - Skill 系统
3. **向量检索增强** - RAG 系统
4. **工作流编排** - Pipeline 系统
5. **约束验证系统** - 规则引擎
6. **状态管理** - 状态机

## 支持语言

| 语言 | 测试框架 | 文件扩展名 |
|------|---------|-----------|
| Python | pytest | .py |
| JavaScript | Jest | .js, .jsx |
| TypeScript | Jest | .ts, .tsx |
| Java | JUnit 5 | .java |
| Go | go testing | .go |

## 测试层级

| 层级 | 覆盖范围 | 重要性阈值 |
|------|---------|-----------|
| 单元测试 | 函数/方法 | 全模块 |
| 模块测试 | 公开 API | 全模块 |
| 集成测试 | 模块间交互 | 关键/重要模块 |
| 逻辑测试 | 业务流程 | 关键模块 |
| E2E 测试 | 完整场景 | 关键模块 |

## 智能测试策略

根据模块重要性自动分配测试资源：

| 重要性 | 测试层级 | 测试深度 | 预估用例数 |
|--------|---------|---------|-----------|
| 关键 (≥0.8) | 全 5 层 | full | 40-60 |
| 重要 (0.6-0.8) | 4 层 | standard | 25-40 |
| 中等 (0.4-0.6) | 3 层 | basic | 15-25 |
| 低 (<0.4) | 2 层 | minimal | 5-15 |

## 输出示例

### 项目模式
```
[*] 项目模式: 分析 D:/动画/众生界
  |-- 扫描项目结构...
  |    |-- 文件数: 38
  |-- 检测主语言...
  |    --> 检测到: python
  |-- LLM深度分析...
  |    |-- 项目类型: ai-multi-agent
  |    --> 检测到模式: [multi_agent, vector_retrieval, workflow]
  |-- 生成智能测试策略...
  |    --> 生成 9 个模块策略
  |-- 生成测试用例...
  |    --> 生成 280 个测试用例
  |-- 执行测试...

[测试统计]
|-- 总测试用例: 280
|-- 通过: 256
|-- 失败: 24
--> 跳过: 0

[覆盖率]
|-- 代码覆盖率: 85%
|-- 功能覆盖率: 98%
```

### 文件模式
```
[*] 文件模式: 分析 src/utils.py
  |-- 分析文件结构...
  |    |-- 语言: python
  |    |-- 函数: 5
  |    |-- 类: 2
  |-- 生成测试用例...
  |    |-- 生成 14 个测试用例
  |    |-- 写入: tests/generated/test_utils.py
  |    |-- 预估覆盖率: 100%
  |-- 执行测试...

[测试统计]
|-- 总测试用例: 14
|-- 通过: 14
|-- 失败: 0
--> 跳过: 0
```

## 参数说明

### 项目模式参数

| 参数 | 默认值 | 说明 |
|------|--------|------|
| target | "." | 项目目录 |
| --scope | "full" | 测试范围 (full/module/logic/e2e) |
| --language | "auto" | 指定语言 |
| --no-execute | false | 仅分析不执行 |

### 文件模式参数

| 参数 | 默认值 | 说明 |
|------|--------|------|
| target | 必需 | 文件路径 |
| --test-type | "unit" | 测试类型 (unit/integration/e2e) |
| --output | 自动 | 输出目录 |
| --no-execute | false | 仅生成不执行 |

## 架构

```
test-logic/
├── SKILL.md                  # Skill 定义
├── skill_runner.py           # 双模式入口
├── self_test.py              # 自测脚本
├── README.md                 # 本文档
├── core/
│   ├── __init__.py           # 包初始化
│   ├── interfaces.py         # 数据结构定义
│   ├── project_scanner.py    # 项目扫描器
│   ├── language_detector.py  # 语言检测器
│   ├── llm_analyzer.py       # LLM 分析器
│   ├── dependency_analyzer.py# 依赖分析器
│   ├── importance_evaluator.py# 重要性评估器
│   ├── smart_test_strategy.py# 智能策略生成器
│   ├── test_generator.py     # 项目级测试生成
│   ├── test_executor.py      # 测试执行器
│   └── single_file_generator.py # 文件级测试生成
├── knowledge/
│   ├── language_rules.json   # 语言检测规则
│   └── pattern_signatures.json # AI 模式签名
├── templates/                # 多语言模板目录
│   ├── python/
│   ├── javascript/
│   ├── typescript/
│   ├── java/
│   └── go/
└── docs/
    ├── README.md             # 详细文档
    └── EXAMPLES.md           # 使用示例
```

## 自测

验证 Skill 功能：

```bash
cd ~/.agents/skills/test-logic
python self_test.py
```

预期输出：
```
==================================================
 test-logic Skill 自测报告
==================================================

[1] 项目扫描测试              [PASS]
[2] 语言检测测试              [PASS]
[3] LLM分析测试               [PASS]
[4] 依赖分析测试              [PASS]
[5] 重要性评估测试            [PASS]
[6] 测试策略生成测试          [PASS]
[7] 测试生成器测试            [PASS]
[8] 测试执行器测试            [PASS]

==================================================
 测试结果: 8 PASSED, 0 FAILED
==================================================
```

## 与 test-generator 关系

test-logic 已整合 test-generator 的单文件生成能力：

| 场景 | 推荐 Skill |
|------|-----------|
| 测试单个文件 | test-logic 文件模式 |
| 测试整个项目 | test-logic 项目模式 |
| 快速生成测试 | test-logic 文件模式 |
| 深度分析项目 | test-logic 项目模式 |

## 常见问题

### Q: 如何判断使用哪种模式？
A: Skill 自动判断：
- 输入是文件路径 → 文件模式
- 输入是目录路径 → 项目模式

### Q: 生成的测试文件在哪里？
A:
- 文件模式：`<文件所在目录>/tests/generated/`
- 项目模式：`<项目根目录>/tests/generated/`

### Q: 支持哪些测试框架？
A:
- Python: pytest
- JavaScript/TypeScript: Jest
- Java: JUnit 5
- Go: go testing

### Q: 如何自定义测试输出？
A: 使用 `--output` 参数指定目录

## 许证

MIT License

## 作者

coffeeliu

## 更新日志

### v1.0 (2026-04-11)
- 初始版本
- 支持项目模式和文件模式
- 整合 test-generator 单文件能力
- 支持 5 种语言
- 6 种 AI 模式检测