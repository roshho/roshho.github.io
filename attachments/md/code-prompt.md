---
layout: reference
title: Code prompt
description: A prompt for documenting a codebase with architecture diagrams and a suggested reading order.
permalink: /code-prompt/
---

Analyze the entire codebase without modifying any existing application code.

Create a `docs/architecture.md` file containing the following Mermaid diagrams:

1. High-level system architecture showing frontend, backend, database and external services.
2. File-level dependency graph showing which files import or depend on one another, grouped by directory.
3. Function-level call graph showing how important functions interact across files.
4. Sequence diagram tracing a representative user action from the frontend through the backend to the database.

For each diagram:
- Use actual filenames and function names.
- Label arrows with the relationship, such as imports, calls, HTTP requests or database queries.
- Explain the responsibility of each major file.
- Exclude node_modules, generated files, build artifacts and irrelevant configuration.
- Separate large diagrams into smaller, readable diagrams.
- Verify relationships against the source code rather than assuming them.

Also identify the application entry points and recommend the order in which I should read the files to understand the codebase.

The goal is to help a developer unfamiliar with the repository understand its structure and execution flow.
