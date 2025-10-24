# Quickstart

This repository currently contains documentation scaffolding. As you add code, use this quickstart to keep docs complete and consistent.

## 1) Add or import code
- Place your source files in the repository (structure is up to your project)
- Prefer clear public entry points (e.g., exported functions/classes, endpoints)

## 2) Document public APIs
- For each new function/class/module/endpoint, create a page under `docs/api/`
- Start from `docs/templates/API_TEMPLATE.md`

## 3) Document components (if any)
- For UI libraries/apps, create pages under `docs/components/`
- Start from `docs/templates/COMPONENT_TEMPLATE.md`

## 4) Keep examples runnable
- Ensure examples compile/run with minimal setup
- Show typical usage and one edge case

## 5) Cross-link and maintain
- Link related APIs/components/guides
- Update docs whenever behavior or signatures change

## Next steps
- Choose a docs site generator (optional): MkDocs, Docusaurus, Docsify
- Automate docs checks in CI (lint for broken links, spellcheck)
