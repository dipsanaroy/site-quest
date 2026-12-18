# Repository Structure

This repository uses a **branch-per-project** pattern. Each project lives on its own branch as a self-contained folder.
The `main` branch is the aggregate. Works on union of disjoint sets concept.

If it's something new, I name this structure: `Branch Monorepo`.
This document explains the rules, the reasoning, and the recipes for working with the repository.

---

## The Pattern

    Repository: site-quest
    │
    ├── dev branch             →  all project folders merged + root files (development)
    ├── main branch            →  all project folders merged + root files (stable)
    ├── new branch             →  locked template (always empty)
    ├── docs branch            →  all documents related to aggregate branch
    ├── 1_html                 →  one per module, contains only W001_HTML/ (e.g., 1_html)
    └── 2_css                  →  future module

### Visual

    ┌───────────────────────────────────────────────┐
    │  main                                         │
    │  ├── LICENSE         (root)                   │
    │  ├── README.md       (root)                   │
    │  ├── STRUCTURE.md    (this file)              │
    │  ├── CHANGELOG.md    (root)                   │
    │  ├── W001_HTML/      ← module folder          │
    │  └── W002_CSS/       ← future module          │
    └───────────────────────────────────────────────┘

    ┌───────────────────────────────────────────────┐
    │  1_html                                       │
    │  └── W001_HTML/                               │
    │      ├── LICENSE     (module's own)           │
    │      ├── README.md                            │
    │      ├── g-dark-mode.css                      │
    │      └── 001_Basics/                          │
    │          ├── index.html                       │
    │          └── README.md                        │
    └───────────────────────────────────────────────┘

    ┌───────────────────────────────────────────────┐
    │  new    ← LOCKED — always empty               │
    └───────────────────────────────────────────────┘

---

## Rules

1. **Each module branch contains ONLY the module folder.**
   No root files, no shared README, no shared LICENSE. Just `W00X_Module/`.

2. **Shared files live on `main` only.**
   Root `LICENSE`, `README.md`, and `STRUCTURE.md` exist on `main`.
   They do not appear on module branches.

3. **Never edit `main` directly.**
   All changes come via pull requests from module branches.

4. **Never edit `new`.**
   It is the template for creating new branches. It stays empty, always.

5. **If a module branch gets polluted (wrong files, wrong structure),
   delete it and recreate from `new`.** Do not try to fix it manually.

6. **Licenses:** Each module carries its own `LICENSE` file inside its
   folder. The root `LICENSE` covers only the repo structure, not the code.

---

## Why This Pattern?

| Goal | How this pattern achieves it |
| :-- | :-- |
| **Fork only what you need** | Fork a module's branch → get only that module |
| **Independent lifecycles** | Each module lives on its own branch, merges into `main` when ready |
| **Clean merges** | Module branches only *add* a folder — no conflicting files |
| **Discoverable** | `main` shows every module as a folder |
| **Different licenses per module** | Each module's LICENSE is self-contained |
| **Small local clones** | Clone a specific branch to get only one module |

---

## Recipes

### Creating a new module

```bash
# 1. Clone the empty template branch
git clone -b new https://github.com/dipsana/site-quest.git

# 2. Rename the folder to the branch name
# Example: site-quest → 1_html
cd 1_html

# 3. Create the module folder
mkdir W001_HTML

# 4. Add files (src, README, LICENSE, etc.)

# 5. Commit and push
git add W001_HTML/
git commit -m "feat: add W001_HTML"
git push origin 1_html

# 6. Open a PR on GitHub: 1_html → dev
# 7. Merge once ready
# 8. If Stable, open a PR on GitHub: dev → main
# 9. Merge once ready
```

### Working on an existing module

**If local copy is missing:**

```bash
# 1. Clone the existing branch, e.g., 1_html
git clone -b 1_html https://github.com/dipsana/site-quest.git

# 2. Rename the folder to the branch name
# Example: site-quest → 1_html
cd 1_html
```

```bash
# 3. Dig into the folder
git checkout 1_html
cd W001_HTML
# 4. edit, commit, push
git add .
git commit -m "fix: ..."
git push

# 5. Changes appear on the branch immediately.
# 6. When stable, open a PR to merge from 1_html to dev.
# 7. After final checks, open a PR to merge from dev to main.
```

### Forking a single module (GitHub UI)

1. Navigate to the module's branch (e.g., 1_html)
2. Click the "Fork" button
3. You now own a copy of just that module

### Forking the whole repository

1. Stay on the main branch
2. Click "Fork"
3. You get everything — all branches, all modules

### Cloning locally

```bash
# One module at a time:
git clone -b 1_html https://github.com/dipsana/site-quest.git 1_html
cd 1_html/W001_HTML

# Later, for another module:
git clone -b 2_css https://github.com/dipsana/site-quest.git 2_css
cd 2_css/W002_CSS

# Clone the whole repo:
git clone https://github.com/dipsana/site-quest.git
```

### Recovering a polluted branch

```bash
git checkout new
git branch -D 1_broken-branch
git checkout -b 1_new-branch
# re-add the folder correctly
git push -f origin 1_new-branch
```

---

## Naming Convention

    Language prefix:   <number>_   (1_html, 2_css)
    Branch name:       <number>_<module>          e.g., 1_html
    Folder inside:     W00X_<Module_Name>         e.g., W001_HTML

Examples:

| Module name | Branch name | Folder name |
|-------------|-------------|-------------|
| HTML        | 1_html      | W001_HTML   |
| CSS         | 2_css       | W002_CSS    |
| JavaScript  | 3_js        | W003_JS     |

---

## Local Directory Layout

Each module is cloned into its own folder, checked out to its own branch:

    site-quest\
    ├── 1_html/              (git repo, branch: 1_html)
    │   └── W001_HTML/
    └── 2_css/               (git repo, branch: 2_css)
        └── W002_CSS/

Each folder is an independent working copy. No branch switching required.

---

## Safety Rails

- **`new` is locked on GitHub.** Do not unlock it unless you are
  intentionally rebuilding the template.
- **Never force-push to `main`.**
- **Always PR before merging into `main`.**

---

## Note

The `new` branch is not truly empty — Git cannot create a branch without a commit, so it holds a minimal placeholder. It is *conceptually* empty (no project code) and literally named `new` so its purpose is obvious: create new module branches from it. It is locked and never modified directly.

---

## Change flow

Two valid flows, depending on scope:

**Type 1 — single change (minimum 2 PRs):**

```text
change branch → dev  →  main
                (PR 1)   (PR 2)
```

**Type 2 — multiple changes batched (2 or more PRs to `dev`, then 1 to `main`):**

```text
docs         → dev
1_<module>   → dev
                ↓
              main
                (PR 3)
```

Every change — **even a one-word fix** — goes through a Pull Request. There is no direct commit-and-push path.

---

## Git Commit Conventions

This repository uses a custom commit convention to distinguish learning examples, documentation, assets, and maintenance work.

Following this convention is not compulsory. It is simply a way to keep commit history cleaner and easier to understand over time. Small inconsistencies are fine; the goal is consistency, not perfection.

Prefer concise and specific commit descriptions.

### Format

```text
<type>(<branch_name>/<scope>): <description>
```

### Types

| Type | Purpose |
| --- | --- |
| `learn` | Changes to learning examples or exercises |
| `docs` | Documentation and README changes |
| `assets` | Adding or updating repository assets |
| `fix` | Correcting errors in existing examples |
| `refactor` | Restructuring without changing behavior |
| `chore` | General maintenance |

### Scopes

The branch name identifies where the change belongs in the repository, while the scope identifies the relevant technology or area.

Examples: `html`, `css`, `js`, `git`.

Use `root` for repository-level changes that do not belong to a particular learning branch.

### Examples

```text
learn(1_html/html): update social preview metadata examples
learn(3_js/js): add array iteration examples
docs(root/html): clarify image format recommendations
assets(2_css/html): add social preview image
fix(1_html/css): correct selector specificity example
chore(root/git): update repository configuration
```

---

## Two histories (why the PR-gated flow is a feature, not a flaw)

This structure deliberately maintains **two separate histories**:

- **Aggregate history → Pull Requests.** For the whole collection, the PRs are the record. They are short, clear, numbered, and written as markdown documents — they say *what* changed and *why*, at a glance.

- **Per-module history → commits + `CHANGELOG.md`.** Inside each independent module branch, the commits tell that module's own story.

Some reviewers argue the commit history is "not prominent." In this structure, that is by design: the PR layer is the prominent history at the collection level; commits are the detailed history at the module level. The separation is intentional and, in this scenario, clearer than a single undifferentiated log.

A local archive of PRs is kept under `release-notes/` for offline reference.

---

## Trade-offs at a glance

| Advantage | Disadvantage |
| --- | --- |
| **Independent modules** | **More branch management** |
| **One collection, separate modules** | **Less familiar Git workflow** |
| **Easy to distribute individual modules** | **More setup at the beginning** |
| **Consistent module structure** | **Some repository-wide changes need extra care** |

---

## Advantages

1. **Independent modules** — Every module gets its own branch, history, documentation, and build process.
2. **One collection, separate modules** — `main` lets someone see all modules together, while each `1_<module>` branch keeps its module separate.
3. **Good fit for learning repositories** — A learner can pick one module and focus on it.
4. **Individual module distribution** — A module branch can be obtained and worked on independently.
5. **Per-module licensing** — Independent modules can have their own licenses.
6. **Consistent module creation** — New modules start from the same `new` branch and follow the same structure.
7. **Modules can evolve independently** — Different modules can use different dependencies or structures.
8. **Clear history at two levels** — PRs explain changes to the collection, while module commits and `CHANGELOG.md` preserve the details.
9. **Clean aggregation** — Independent modules occupy separate folders, reducing interference.

---

## Disadvantages

1. **It is unfamiliar** — Most developers expect branches to represent versions.
2. **There is an extra learning curve** — Someone needs to understand Git before the workflow starts feeling natural.
3. **It is not meant for ordinary projects** — Designed around learning repositories.
4. **The initial setup can be annoying** — Requires extra steps and discipline.
5. **Root-level changes need attention** — Shared file changes must be deliberately propagated.
6. **The PR workflow adds overhead** — Even tiny fixes take more steps.
7. **Special branches must remain special** — `main`, `dev`, `docs`, and `new` each have a defined purpose.
8. **Some tools may not expect this layout** — Tools expecting one repo per project may need configuration.

---

## Questions?

Open an issue. This document is meant to evolve with the pattern.

— Dipsana
