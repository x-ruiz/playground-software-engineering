# Playground: Software Engineering

Incubator monorepo for prototyping applications and software design ideas before graduating mature projects into their own standalone repositories.

## Repository Layout

```text
playground-software-engineering/
├── .gitignore
└── README.md
```

New projects start as self-contained top-level directories (with their own `README.md`, `specs/`, and path-scoped `.github/workflows/`).

## Projects

| Project | What it is | Status |
| :--- | :--- | :--- |
| _None incubating_ | New projects start as top-level directories. | |

## Graduated Projects

| Project | Now lives in |
| :--- | :--- |
| GRE study tool (`gre-study-tool`) | [`project-gre-compass`](https://github.com/x-ruiz/project-gre-compass) (full history preserved) |

## Graduation Convention

Each project directory is strictly self-contained (zero cross-project relative imports) so it can be extracted into a dedicated repository via `git subtree split` alongside its path-scoped workflows in `.github/workflows/`.
