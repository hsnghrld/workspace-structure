# Workspace Structure

This workspace contains all of my software projects, organized by **ownership** and **intent**.
The goal is to keep projects easy to find, maintain, archive, and scale over time.

---

## Top-Level Structure

```bash
workspace/
├── personal/
├── external/
└── sandbox/
```

### Ownership Rule
- **personal/** → projects I own and maintain
- **external/** → cloned or forked projects from others
- **sandbox/** → disposable experiments and short-lived work

Ownership is always decided **before** categorization.

---

## Personal Projects

```bash
personal/
├── products/
├── tools/
├── research/
├── learning/
└── archive/
```

### Categories

#### `products/`
Serious, long-lived projects that deliver real value.
- Actively maintained or in maintenance mode
- Can be commercial, open-source, or internal systems

#### `tools/`
Reusable utilities, libraries, or frameworks.
- Intended to support multiple projects
- Not end-user products by themselves

#### `research/`
R&D, experiments, benchmarks, proofs of concept.
- Goal: reduce uncertainty or explore ideas
- May be temporary, but not disposable

#### `learning/`
Projects created for skill acquisition.
- Tutorials, courses, practice repositories
- Not expected to evolve into products

#### `archive/`
Inactive or abandoned projects.
- Moved here based on **status**, not age
- Can be organized internally by year or period

Example:

```bash
archive/
├── pre-2021/
├── 2022/
└── 2023/
```

---

## External (cloned) Projects

```bash
external/
├── frameworks/
├── libraries/
├── infrastructure/
├── examples/
└── references/
```

External projects are grouped by **usage intent**, not by author.

### Categories

- **frameworks/** → major platforms (e.g. Spring, React)
- **libraries/** → smaller reusable components
- **infrastructure/** → tooling, configs, platforms (Kafka, Redis, etc.)
- **examples/** → demo or sample projects
- **references/** → read-only inspiration or study material

External projects should not be modified unless explicitly forked.

---

## Sandbox

```bash
sandbox/
├── spikes/
├── benchmarks/
└── temp/
```

Sandbox is for work that is **expected to be deleted**.

Rule of thumb:
> If deleting it tomorrow wouldn’t hurt, it belongs here.

---

## Classification Rules

1. **Ownership first**
   - Mine → `personal/`
   - Cloned → `external/`

2. **Single primary intent**
   - Each project has one dominant purpose

3. **Status beats age**
   - Old but useful → keep its category
   - No longer relevant → move to `archive/`

4. **No tech-based top-level folders**
   - Avoid `java/`, `spring/`, `react/`, etc.
   - Technology is metadata, not structure

---

## Project-Level Conventions

Each project should have a `README.md` containing:

```
Project Name

Status: ACTIVE | MAINTENANCE | ARCHIVED

Purpose: One or two sentences explaining why this project exists.
```

If the purpose is unclear, the project likely belongs in `archive/` or `sandbox/`.

---

## Naming Conventions

- Repository names use **kebab-case**
- Folder names are lowercase and plural where applicable

---

## Guiding Principle

This structure prioritizes:
- Clarity over cleverness
- Intent over technology
- Long-term scalability over short-term convenience
