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

### `sandbox/`

**Definition**  
Work that is **intentionally short-lived** and has **no long-term commitment**.

> If deleting it causes no regret → it belongs in `sandbox/`.

---

### `sandbox/spikes/`

#### What goes here

**Exploratory code to answer a question.**

-   “Can this work?”
    
-   “How does X behave?”
    
-   “Is this approach viable?”
    

#### Characteristics

-   Narrow scope
    
-   Often ugly or incomplete
    
-   May be thrown away or rewritten properly later
    

#### Examples

-   Testing a new Spring scheduling approach
    
-   Trying a Redis Lua script
    
-   Exploring JobRunr vs Quartz behavior
    
-   Verifying OAuth edge cases
    

#### Promotion rule

-   If it becomes valuable knowledge → rewrite & move to `research/`
    
-   If it becomes real → rewrite & move to `products/` or `tools/`
    

---

### `sandbox/benchmarks/`

#### What goes here

**Performance or comparison experiments.**

-   Measuring speed, memory, throughput
    
-   Comparing libraries or algorithms
    
-   Load tests, stress tests, microbenchmarks
    

#### Characteristics

-   Data-driven
    
-   Often synthetic inputs
    
-   Results matter more than code quality
    

#### Examples

-   JMH benchmarks for serialization
    
-   Kafka vs RabbitMQ throughput test
    
-   Redis vs Postgres latency comparison
    
-   JVM GC experiments
    

#### Promotion rule

-   If results are reusable or referenced → move to `research/`
    
-   If benchmark becomes a maintained suite → move to `tools/`
    

---

### `sandbox/temp/`

#### What goes here

**Pure throwaway work.**

-   Scratch code
    
-   One-off scripts
    
-   Debug reproductions
    

#### Characteristics

-   No documentation
    
-   No intention to maintain
    
-   Created to unblock yourself quickly
    

#### Examples

-   Minimal repro for a bug
    
-   Quick SQL or curl scripts
    
-   “Let me just try this” code
    
-   Debugging a serialization issue
    

#### Cleanup rule

-   Should be safe to delete at any time
    
-   Periodically empty this folder
    

---

### Decision cheat-sheet

| Question | Folder |
| --- | --- |
| “Am I exploring an idea?” | `spikes/` |
| “Am I measuring or comparing?” | `benchmarks/` |
| “Will I delete this soon?” | `temp/` |
| “Could this become real later?” | `spikes/` |
| “Only the result matters, not the code?” | `benchmarks/` |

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
