# 安裝方式：Claude / Codex

本文件說明如何安裝 `ai-stock-report-generator` Skill。

Skill 檔案位置：

```text
skills/ai-stock-report-generator/SKILL.md
```

## 1. Codex 安裝方式

Codex Skill 是一個資料夾，裡面至少要有 `SKILL.md`。`SKILL.md` 需要包含 YAML frontmatter，例如 `name` 與 `description`。

### Windows

在 PowerShell 執行：

```powershell
$skillRoot = "$env:USERPROFILE\.codex\skills\ai-stock-report-generator"
New-Item -ItemType Directory -Force $skillRoot
Copy-Item .\skills\ai-stock-report-generator\SKILL.md "$skillRoot\SKILL.md" -Force
```

確認：

```powershell
Get-Content "$env:USERPROFILE\.codex\skills\ai-stock-report-generator\SKILL.md" -TotalCount 10
```

然後重啟 Codex。

### macOS / Linux

```bash
mkdir -p ~/.codex/skills/ai-stock-report-generator
cp skills/ai-stock-report-generator/SKILL.md ~/.codex/skills/ai-stock-report-generator/SKILL.md
```

然後重啟 Codex。

### Codex 使用方式

```text
2303 //ai-stock-report-generator
```

或：

```text
使用 ai-stock-report-generator，幫我做 2303 的估值和簡報
```

## 2. Claude Code 安裝方式

Claude Agent Skills / Claude Code Skills 同樣使用 `SKILL.md`。每個 Skill 是一個資料夾，資料夾中包含 `SKILL.md` 與可選的 scripts、references、assets。

### 專案層級安裝

適合只在某一個 repo 使用：

```bash
mkdir -p .claude/skills/ai-stock-report-generator
cp skills/ai-stock-report-generator/SKILL.md .claude/skills/ai-stock-report-generator/SKILL.md
```

### 使用者層級安裝

適合在所有專案使用：

```bash
mkdir -p ~/.claude/skills/ai-stock-report-generator
cp skills/ai-stock-report-generator/SKILL.md ~/.claude/skills/ai-stock-report-generator/SKILL.md
```

Windows PowerShell 可用：

```powershell
$skillRoot = "$env:USERPROFILE\.claude\skills\ai-stock-report-generator"
New-Item -ItemType Directory -Force $skillRoot
Copy-Item .\skills\ai-stock-report-generator\SKILL.md "$skillRoot\SKILL.md" -Force
```

安裝後重啟 Claude Code。

### Claude 使用方式

```text
使用 ai-stock-report-generator，幫我產出 2303 的財務模型與投資簡報
```

或：

```text
2303 //ai-stock-report-generator
```

## 3. 驗證安裝

確認 Skill frontmatter 包含：

```yaml
---
name: ai-stock-report-generator
description: ...
---
```

確認說明中包含以下能力：

- Excel 財務模型
- 投資分析 PPTX
- 成長預測儀表板
- DCF + 相對估值分析
- KD / MACD
- K 線型態圖表
- HTML / PNG 圖表輸出

## 4. 官方文件

- OpenAI Codex Skills：<https://developers.openai.com/codex/skills>
- Claude Agent Skills：<https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview>
- Claude Code Skills：<https://code.claude.com/docs/en/skills>
