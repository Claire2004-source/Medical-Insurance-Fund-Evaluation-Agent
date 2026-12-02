# 🚀 医保比赛智能体系统快速启动指南

## 环境要求
- Python 3.10+
- pip/venv
- 已安装 dependencies

---

## 📋 启动步骤（Windows）

### 1️⃣ 打开命令提示符（CMD）或 PowerShell，进入项目目录

```bash
cd D:\清华科研\横向项目\医保比赛
```

### 2️⃣ 进入后端目录并激活虚拟环境

```bash
cd backend

# 如果还没有创建虚拟环境，先创建
python -m venv .venv

# 激活虚拟环境
.venv\Scripts\activate
```

### 3️⃣ 安装依赖

```bash
pip install -r requirements.txt
```

### 4️⃣ 运行测试验证系统

```bash
pytest -v
```

✅ 如果所有测试通过，说明系统安装正确。

### 5️⃣ 启动后端服务器

```bash
uvicorn app.main:app --reload --port 8000
```

✅ 看到以下消息说明成功：
```
Uvicorn running on http://127.0.0.1:8000
```

访问：http://127.0.0.1:8000/docs （FastAPI Swagger文档）

---

### 6️⃣ 在另一个终端启动前端（可选）

```bash
cd D:\清华科研\横向项目\医保比赛\frontend

npm install
npm run dev
```

访问：http://localhost:5173

---

## 🧪 测试命令

### 运行所有测试
```bash
pytest -v
```

### 运行特定测试文件
```bash
pytest tests/test_agents.py -v
pytest tests/test_pipeline.py -v
```

### 运行特定测试
```bash
pytest tests/test_agents.py::test_agents_run_minimal -v
pytest tests/test_pipeline.py::test_pipeline_end_to_end_and_audit_trace -v
```

---

## 📡 API 快速测试

### 健康检查
```bash
curl http://127.0.0.1:8000/health
```

### 上传 RCT 文档
```bash
curl -X POST http://127.0.0.1:8000/upload/document \
  -F "file=@mock_data/sample_rct.txt" \
  -F "kind=rct"
```

### 上传 RWD 数据集
```bash
curl -X POST http://127.0.0.1:8000/upload/rwd-csv \
  -F "file=@mock_data/rws_mock_patients.csv"
```

### 执行药物评估
```bash
curl -X POST http://127.0.0.1:8000/drug/evaluate \
  -H "Content-Type: application/json" \
  -d '{
    "drug_name": "示例新药A",
    "indication": "晚期非小细胞肺癌",
    "comparator": "标准治疗",
    "annual_drug_cost": 120000,
    "comparator_annual_cost": 80000,
    "target_population": 50000,
    "expected_uptake_rate": 0.08,
    "document_ids": ["doc-id"],
    "dataset_id": "dataset-id"
  }'
```

---

## 🧠 使用智能体的代码示例

### 单个智能体用法

```python
from app.agents import PlannerAgent
from app.schemas_agents import PlannerInput

# 创建智能体
planner = PlannerAgent()

# 准备输入
input_data = PlannerInput(
    task_id="my-task-001",
    drug_name="示例新药A",
    indication="晚期非小细胞肺癌",
    comparator="标准治疗",
    document_ids=["doc1", "doc2"],
    dataset_id="dataset-123"
)

# 执行
output = planner.run(input_data)
print(f"计划步骤: {output.plan_steps}")
```

### 完整管道用法

```python
from app.services.evaluation_pipeline import EvaluationPipeline
from app.schemas import EvaluationRequest

pipeline = EvaluationPipeline()

request = EvaluationRequest(
    drug_name="示例新药A",
    indication="晚期非小细胞肺癌",
    comparator="标准治疗",
    annual_drug_cost=120000,
    comparator_annual_cost=80000,
    target_population=50000,
    expected_uptake_rate=0.08,
    document_ids=["doc1"],
    dataset_id="dataset-123"
)

# 执行完整评估管道
report = pipeline.run(request)

# 获取结果
print(f"任务ID: {report.task_id}")
print(f"最终建议: {report.final_recommendation}")
print(f"预算影响: {report.annual_budget_impact}")
```

---

## 📊 智能体执行流程

```
┌─────────────────────────────────────────────────────────────┐
│ 1. PlannerAgent                                             │
│    └─ 制定评估计划，选择文档和数据集                         │
├─────────────────────────────────────────────────────────────┤
│ 2. RctEvidenceAgent                                         │
│    └─ 从临床文档提取 RCT 证据                               │
├─────────────────────────────────────────────────────────────┤
│ 3. RwsEvidenceAgent                                         │
│    └─ 加载并分析真实世界数据 (RWD)                          │
├─────────────────────────────────────────────────────────────┤
│ 4. CohortBuilderAgent                                       │
│    └─ 从 RWD 中构建研究队列                                 │
├─────────────────────────────────────────────────────────────┤
│ 5. CausalInferenceAgent                                     │
│    └─ 进行因果推断分析                                      │
├─────────────────────────────────────────────────────────────┤
│ 6. EconomicModelAgent                                       │
│    └─ 计算经济学预算影响                                    │
├─────────────────────────────────────────────────────────────┤
│ 7. NegotiationAgent                                         │
│    └─ 基于证据和经济学提出谈判建议                          │
├─────────────────────────────────────────────────────────────┤
│ 8. AuditAgent                                               │
│    └─ 验证审计追踪一致性                                    │
├─────────────────────────────────────────────────────────────┤
│ 9. ReportGenerator                                          │
│    └─ 生成最终 Markdown 报告                                │
└─────────────────────────────────────────────────────────────┘
```

---

## 📂 关键文件位置

| 文件 | 位置 | 说明 |
|------|------|------|
| 智能体代码 | `backend/app/agents/` | 所有智能体实现 |
| 数据模型 | `backend/app/schemas_agents.py` | 输入/输出结构 |
| 评估管道 | `backend/app/services/evaluation_pipeline.py` | 编排逻辑 |
| 审计日志 | `backend/storage/audit_trace.jsonl` | 每次评估的完整日志 |
| 测试 | `backend/tests/` | 单元和集成测试 |
| 模拟数据 | `mock_data/` | 测试用例数据 |

---

## 🔍 查看审计追踪

每次评估执行后，可在以下位置查看完整日志：

```
backend/storage/audit_trace.jsonl
```

每行是一个 JSON 对象，包含：
- `task_id` - 任务ID
- `agent_name` - 执行的智能体
- `input_summary` - 输入摘要
- `output_summary` - 输出摘要
- `created_at` - 执行时间
- 其他元数据

### 查看任务的所有步骤

```bash
# 获取任务 ID（从评估响应或报告中获取）
# 然后使用 API 端点：
curl http://127.0.0.1:8000/tasks/{task_id}/trace
```

---

## ⚠️ 常见问题

### Q: 虚拟环境激活失败？
A: 确保你在 `backend` 目录中，使用正确的命令：
```bash
cd backend
.venv\Scripts\activate  # Windows
source .venv/bin/activate  # macOS/Linux
```

### Q: pytest 找不到模块？
A: 确保虚拟环境已激活，且依赖已安装：
```bash
pip install -r requirements.txt
```

### Q: 后端启动失败？
A: 检查 8000 端口是否被占用，使用其他端口：
```bash
uvicorn app.main:app --reload --port 8001
```

### Q: 数据库连接问题？
A: 检查 `backend/app/core/config.py` 中的数据库配置。

---

## ✅ 验证系统运行正常

运行以下检查清单：

- [ ] 虚拟环境已激活
- [ ] `pip install -r requirements.txt` 成功
- [ ] `pytest -v` 所有测试通过
- [ ] `curl http://127.0.0.1:8000/health` 返回 `{"status":"ok"}`
- [ ] 前端服务已在 `http://localhost:5173` 运行（可选）

✅ 完成以上步骤，系统即可正常使用！

---

## 📚 下一步

1. 📖 阅读 `README.md` 了解系统架构
2. 🧪 运行测试了解智能体工作流
3. 📤 上传测试数据：`mock_data/sample_rct.txt` 和 `mock_data/rws_mock_patients.csv`
4. 🚀 执行药物评估
5. 📊 查看生成的报告和审计日志

---

祝你使用愉快！🎉
