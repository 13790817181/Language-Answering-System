# 自然语言问数系统 · Agent

> Language-Answering-System — 基于自然语言的数据查询（Text-to-SQL / 问数）系统，本仓库为 **Agent** 模块。

## 环境要求

- Python >= 3.12

## 快速开始

```powershell
# 创建虚拟环境（已存在可跳过）
python -m venv .venv

# 激活虚拟环境（Windows PowerShell）
.venv\Scripts\Activate.ps1

# 安装项目依赖
pip install -e .
```

## 项目结构

```
agent/
├── pyproject.toml   # 项目元信息与依赖声明
├── .gitignore       # Git 忽略规则
└── .venv/           # 本地虚拟环境（不纳入版本控制）
```

## 开发流程

```powershell
git add .
git commit -m "描述本次改动"
git push
```

## 许可证

暂未指定。
