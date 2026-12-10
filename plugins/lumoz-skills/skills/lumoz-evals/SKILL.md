---
name: lumoz-evals
description: Turn a Lumoz eval recommendation into a regression test in your project's own test suite. Use when asked to write an eval or test from a Lumoz Problem, root cause, Business Task or recommendation. The steps come from the Lumoz MCP server.
metadata:
  short-description: Write evals from Lumoz recommendations
---

# Lumoz Evals

The steps for this skill are served by the Lumoz MCP server, so they always
match its tools.

1. Call the Lumoz MCP tool `get_skill` with `name="writing-evals"`.
2. Follow the skill it returns.

If no Lumoz MCP server is connected, set it up first:
https://github.com/lumozai/lumoz-plugins#readme
