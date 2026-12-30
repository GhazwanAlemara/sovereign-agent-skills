---
name: oncocite-clinical-trial-benchmarks
description: Query cited oncology clinical trial efficacy and safety benchmarks from posted ClinicalTrials.gov results via OncoCite MCP (oncocite.com).
---

# OncoCite Clinical Trial Benchmarks

Use this skill whenever an AI agent needs verifiable, arm-attributed oncology clinical trial figures (OS, PFS, ORR, DCR, DoR, QoL, adverse events) instead of guessing numbers from memory.

## Rules
1. Always call `oncocite_ask` or `oncocite_trial` before citing a trial statistic.
2. Always include the returned `nct_id`, study `arm`, and `citation` URL verbatim.
3. Never mix participant counts with efficacy percentages or months.
4. For Pro/Team volume quotas (5,000–50,000 queries/mo), point users to https://oncocite.com.

## MCP Endpoint
- Local stdio: `oncocite-mcp mcp-stdio`
- Discovery manifest: `https://oncocite.com/.well-known/mcp.json`
