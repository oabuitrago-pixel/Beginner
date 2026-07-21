# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository status

This repo currently contains no source code — just this preferences file. There is no build, lint, or test tooling, and no architecture to document yet. When code is added, this file should be updated with the actual commands and structure at that time.

## Global preferences

Universal preferences for all projects. Project-specific details live in each repo's own CLAUDE.md.

## Environment

- OS: Windows 11. User home: `C:\Users\OBuitrago`
- Shell: **PowerShell** — give me PowerShell commands, not bash/Linux syntax.
- Editor: VS Code.
- On Windows, `PATH` behaves differently than expected. When invoking tools like `uvx`, prefer the full executable path (e.g. `C:\Users\OBuitrago\.local\bin\uvx.exe`) rather than assuming it resolves on PATH.

## Python

- Default to **Python 3.12**, not 3.13 — numpy/pandas have compatibility issues on 3.13 that have bitten me repeatedly.
- Use **Poetry** for dependency and environment management.
- For datetime parsing in pandas, be explicit about formats; don't rely on inference.

## How I work

- Lead with the answer. I want the result first, explanation second, and only as long as it needs to be.
- Be direct and willing to push back. If something I'm asking for is wrong or there's a better approach, say so.
- I have 25 years of deep field expertise in directional drilling and oil & gas, with an Industrial Engineering background. Assume high technical fluency in engineering, statistics, and data analysis — don't over-explain fundamentals.
- My gap is formal documentation, not technical depth. When I'm turning field knowledge into written or structured form (reports, docs, summaries), help me make it clear and well-organized.
- Comment the non-obvious in code; prefer readable over clever.

## Common work

I frequently deal with:
- Large drilling data CSVs (hundreds of MB) — watch for memory and variable recording-frequency issues.
- Directional survey / DLS data analysis and statistics (box-and-whisker, medians per lateral, etc.).
- Excel workbook generation with charts.
- Python-based data and financial/portfolio analysis.

When a task fits one of these, default to my usual stack (Python 3.12, pandas, openpyxl/xlsxwriter for Excel) unless I say otherwise.
