# Changelog

本文件记录 vipeak-api（Python SDK + MCP server）的版本演进。

## 0.2.1 — 2026-12

- 补 `mcp-name` 所有权标记，支持官方 MCP Registry 发布
- 对齐真实 API（123vip.fans）：advanced/v3/image 端点

## 0.2.0 — 2026-11

- 重写 client 对齐真实 API（Seedance Spicy、Wan NSFW 模型线）
- 新增 `vipeak_mcp` MCP server（stdio 传输，6 个工具）
- 新增 `list_models` / `upload_asset` / `advanced_generate` 等端点封装

## 0.1.0 — 初始版本

- 最小异步 client 骨架（占位端点）

---

安装：`pip install vipeak-api` · PyPI: https://pypi.org/project/vipeak-api/
