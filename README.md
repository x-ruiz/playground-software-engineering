# Playground: Software Engineering

Incubator monorepo for prototyping applications and software design ideas before graduating mature projects into their own standalone repositories.

## Repository Layout

```text
playground-software-engineering/
├── .gitignore
├── README.md
└── gre-study-tool/    # GRE study tool (incubating)
```

New projects start as self-contained top-level directories (with their own `README.md`, `specs/`, and path-scoped `.github/workflows/`).

## Projects

| Project | What it is | Status |
| :--- | :--- | :--- |
| [`gre-study-tool`](./gre-study-tool/README.md) | GRE study tool with a frontend UI for displaying study content. | Scaffold |

## Graduation Convention

Each project directory is strictly self-contained (zero cross-project relative imports) so it can be extracted into a dedicated repository via `git subtree split` alongside its path-scoped workflows in `.github/workflows/`.
