# Project Documentation

This repository currently contains no source code. A complete documentation scaffold is provided so new public APIs, functions, and components can be documented immediately as they are added.

## Quick links
- API Reference: `docs/api/README.md`
- Components: `docs/components/README.md`
- Guides: `docs/guides/quickstart.md`
- Templates: `docs/templates/`

## How to document new code
1. For each new function, class, module, or HTTP endpoint, create a page under `docs/api/` using the templates in `docs/templates/API_TEMPLATE.md`.
2. For each new UI component, create a page under `docs/components/` using `docs/templates/COMPONENT_TEMPLATE.md`.
3. Include at least one runnable example per feature. Prefer examples that can be copied and executed with minimal setup.
4. Keep examples minimal, showing the recommended usage and any edge cases.
5. Reference related APIs/components and link between pages for discoverability.

## Conventions by language (when applicable)
- JavaScript/TypeScript: Prefer JSDoc/TSDoc on declarations; mirror important details in `docs/api/`.
- Python: Use docstrings; reflect public signatures and behavior in `docs/api/`.
- Go: Use standard Go doc comments; summarize exported symbols in `docs/api/`.
- Java/Kotlin/C#: Use Javadoc/KDoc/XML docs; add curated examples in `docs/api/`.
- HTTP/REST: Document method, path, path/query params, request/response schemas, status codes, auth, and examples.

If you later adopt a static docs site (e.g., Docusaurus, MkDocs, Docsify), this structure can be used as-is or migrated easily.