# AGENTS.md

This file provides guidance to AI coding agents (Claude Code, Codex, etc.) when working with code in this repository. Tool-specific notes live in companion files such as `CLAUDE.md`.

## Project Overview

This is an ICRC2023 Diversity Session survey analysis project called "Titanite" - a Python-based tool for analyzing diversity-related survey data from the International Cosmic Ray Conference 2023. The project analyzes pre-conference (2023-07-09 to 07-21) and post-conference (2023-09-15 to 09-22) survey responses from 295 participants out of 1,406 conference attendees.

## Quick Start

```bash
# Clone and setup
git clone git@github.com:ICRC2023/surveys.git
cd surveys
uv sync --all-groups

# Verify installation
uv run ti --help

# Run tests
task test

# Serve documentation
task docs:serve
```

## Directory Structure

- **`titanite/`** - Main Python package (cli.py, config.py, core/, analysis.py, preprocess.py)
- **`tests/`** - Test suite with pytest configuration
- **`sandbox/`** - Configuration file (config.toml) and CLI working directory
- **`data/`** - Survey data. `downloaded/` (raw Google Forms exports, git-ignored), `private/` (individual-level pipeline output, git-ignored), `public/` (anonymized extract, committed)
- **`docs/`** - titanite framework docs (Zensical, `zensical.toml`)
- **`reports/`** - ICRC2023 survey-results reports (Quarto, `reports/_quarto.yml`)
- **`notebooks/`** - Development and analysis Jupyter Notebooks
- **`Taskfile.yml`** - Task automation for common operations. The project's own tasks live here.
- **`templates/`** - Shared tasks and templates from doks (`Taskfile.yml`, `tasks/*.yml`, `release.md`, `technote.md`). Managed by doks: do not edit these files here; change project settings and tasks in the root `Taskfile.yml`.
- **`.claude/skills/`** - Claude Code skills (`repo-status`, `deps-update`, `docs-sync`, `template-sync`), from doks.
- **`pyproject.toml`**, **`uv.lock`** - Dependency management

## Architecture

### Framework Design (Phase 1-4)

Titanite is now a **pluggable survey processing framework**:

**Core Framework** (`titanite/core/`):
- `SurveySchema` - Abstract base class defining survey-specific rules
- `SurveyProcessor` - 8-step processing pipeline (timestamp, response counter, replace, split, cluster, bin)
- `SecureDataHandler` - Privacy protection (load, suppress, anonymize)
- Dataclasses: `SplitColumnRule`, `ClusterRule`, `BinRule`

**Plugin System** (`plugins/`):
- Each survey gets its own plugin with schema implementation
- Example: `plugins/icrc2023/ICRC2023Schema` (ICRC2023 survey)
- Plugins define: value replacements, geographic splitting, clustering, binning
- Can be extended to support multiple surveys without modifying core

**CLI Interface (`titanite.cli`)**
- Main entry point via `ti` command (use `uv run ti`)
- Commands operate from `sandbox/` directory with `config.toml`
- Most commands support `--read_from`, `--write-dir`, `--load_from` parameters
- `--plugin` option for dynamic schema selection (e.g., `--plugin plugins.icrc2023.ICRC2023Schema`)

**Available CLI Commands:**

- `ti config` - Show configuration (supports `--questions`, `--choices` flags)
- `ti prepare` - Preprocess raw CSV data and generate prepared_data.csv
  - `--plugin PLUGIN_NAME` option for dynamic schema selection
  - Example: `uv run ti prepare data.csv --plugin plugins.icrc2023.ICRC2023Schema`
  - Without `--plugin`: uses default backward-compatible workflow
- `ti anonymize` - Build a publication-safe individual-level dataset from `prepared_data.csv`
  - Drops free-text columns and their `_ja` translations (sentiment scores kept)
  - Truncates `timestamp` to daily resolution
  - Enforces k-anonymity (default `--k 5`) on the schema's `quasi_identifiers`
  - Drops the schema's `public_drop_columns` (geography finer than the quasi-identifiers)
  - Example: `uv run ti anonymize --plugin plugins.icrc2023.ICRC2023Schema`
  - Output: `data/public/public_data.csv` (safe to commit; `prepared_data.csv` is not)
- `ti aggregate` - Build suppressed frequency tables from `prepared_data.csv`
  - `univariate/<col>.csv` for every `categorical_headers` column; `--pair X,Y` (repeatable) for cross-tabs
  - Cells with a count below `--threshold` (default 5) are suppressed
  - Output: `data/public/aggregates/` (safe to commit) — used for the finer
    breakdowns (e.g. `q03_subregional`) that `ti anonymize` drops
- `ti comments` - Extract and analyze free-text responses (q15-q22)
- `ti response` - Create response timeline heatmap
- `ti hbar` - Create histogram for a single variable (WIP)
- `ti hbars` - Create histograms for all variables
- `ti crosstab` - Create single crosstab (WIP)
- `ti crosstabs` - Create crosstabs for all variable pairs
- `ti chi2` - Run chi-square tests for all variable pairs
- `ti p005` - Extract significant correlations (p < 0.05) for specific column with `--save` flag

**Data Pipeline**

1. **Raw Data**: CSV files exported from Google Forms in `data/downloaded/` (local only, git-ignored)
2. **Preprocessing** (`titanite.preprocess`): Categorical conversion, sentiment analysis, clustering
   - Produces `prepared_data.csv` — individual-level, contains free text; local only, do not commit
3. **Anonymization** (`ti anonymize`, `titanite.core.SecureDataHandler`): free-text removal,
   timestamp generalization, k-anonymity — produces `public_data.csv`, which is safe to commit
4. **Analysis** (`titanite.analysis`, `titanite.core`): Statistical analysis and visualization
5. **Configuration** (`titanite.config`): Categorical/numerical headers and survey question mappings

**Data Structure**

- Questions numbered q01-q22 with specific data types
- Categorical headers (q01, q02, q03_regional, etc.) vs numerical headers (q10, q13, sentiment scores)
- Geographic data split into regional/subregional components (UN geoscheme)
- Cluster analysis creates derived columns (q01_clustered, q13q14_clustered, etc.)

### Key Workflows

**Data Preprocessing**
```bash
cd sandbox
uv run ti prepare ../data/downloaded/survey.csv
# Outputs to ../data/private/ (git-ignored, individual-level):
#   prepared_data.csv, categorical_data.csv, sentiment_data.csv
```
`data/private/` holds individual-level data and is never committed. Analysis
commands (`chi2`, `crosstabs`, `hbars`, `p005`, `comments`, `response`) read
from `../data/private/prepared_data.csv` by default. Use `ti anonymize` to
produce the committable `data/public/public_data.csv`.

**Statistical Analysis**
```bash
cd sandbox
uv run ti chi2                    # Chi-square tests for all variable pairs
uv run ti p005 q13 --save         # Extract significant correlations (p < 0.05)
uv run ti crosstabs --save        # Cross-tabulation analysis
```

**Visualization**
```bash
cd sandbox
uv run ti response                # Timeline of survey responses
uv run ti hbars --save            # Histograms for all variables
```

### Data Handling Considerations

**Privacy Protection Requirements**
- Free-text responses (q15-q22) may contain personal information
- Small group statistics risk individual identification
- Implement cell suppression for n<5 cases
- All analysis outputs require privacy review before publication

**Configuration System**
- Survey questions and categories defined in `sandbox/config.toml`
- Categorical variables use ordered categories for consistent plotting
- Geographic data follows UN geoscheme (regional/subregional)

### Visualization Stack

Uses Altair for statistical visualizations:
- Categorical vs Categorical → Heatmaps (`mark_rect`)
- Categorical vs Numerical → Box plots (`mark_boxplot`)
- Numerical vs Numerical → Scatter plots (`mark_point`)
- Text annotations with `mark_text`

Streamlit dashboard available in `sandbox/app.py` for interactive exploration.

## Plugin Development

### Creating a New Survey Plugin

To support a new survey, create a plugin implementing the `SurveySchema` abstract class:

```bash
# Create plugin structure
mkdir -p plugins/your_survey/
touch plugins/your_survey/__init__.py
touch plugins/your_survey/schema.py
```

**Minimal Plugin Implementation:**

```python
# plugins/your_survey/schema.py
from titanite.core import SurveySchema, SplitColumnRule, ClusterRule, BinRule
import pandas as pd


class YourSurveySchema(SurveySchema):
    categorical_headers = ["q01", "q02", ...]
    numerical_headers = ["q10", "q13", ...]
    free_text_columns = ["q15", "q16", ...]

    def get_replace_rules(self) -> dict[str, dict]:
        """Value replacements for standardization."""
        return {}

    def get_split_rules(self) -> list[SplitColumnRule]:
        """Geographic or composite column splitting."""
        return []

    def get_cluster_rules(self) -> list[ClusterRule]:
        """Derived cluster columns."""
        return []

    def get_bin_rules(self) -> list[BinRule]:
        """Numerical column binning."""
        return []
```

**See `PLUGIN_DEVELOPMENT_GUIDE.md` for comprehensive guide:**
- Quick start examples
- Detailed implementation for each rule type
- Best practices and troubleshooting
- Complete ICRC2023Schema reference implementation

### Using a Plugin

```bash
cd sandbox
uv run ti prepare ../data/downloaded/survey.csv --plugin plugins.your_survey.YourSurveySchema
```

## Development Environment

### Code Quality Automation

**Pre-commit Hooks** (`.pre-commit-config.yaml`):

All commits are automatically checked for:
- **Trailing whitespace** - Removed automatically
- **File endings** - Fixed automatically
- **YAML validation** - Syntax checked
- **Large files** - Blocked if > 500KB
- **Secret detection** - Private keys detected
- **Ruff linting** - Auto-fix enabled
- **Conventional commits** - Checked by commitizen in the `commit-msg` hook (installed by `task pre-commit:setup`)

Run manually:
```bash
task pre-commit         # Run all pre-commit hooks
uv run pre-commit run --all-files  # Check all files
```

### Common Tasks (Taskfile.yml)

The project uses Taskfile for task automation. Run `task` to see all available tasks:

```bash
# Development setup
task env:setup          # Set up development environment
task env:clean          # Clean build artifacts

# Code quality
task test               # Run pytest
task format             # Format code with ruff
task lint               # Lint code with ruff
task pre-commit         # Run pre-commit hooks

# Documentation
task docs:build         # Build the titanite docs (Zensical)
task docs:serve         # Serve the titanite docs at http://localhost:8000
task reports:render     # Render the survey-results reports (Quarto)
task reports:preview    # Preview the survey-results reports

# Dependencies
task deps:outdated      # Check for outdated packages
task deps:update        # Update all dependencies

# CLI
task cli:help           # Show CLI help
```

### Documentation Generation

Two independent sites:

- **titanite framework docs** — Zensical (`zensical.toml`), source in `docs/`
  ```bash
  task docs:serve   # http://localhost:8000, auto-reload
  task docs:build   # one-time build into site/
  ```
- **ICRC2023 survey-results reports** — Quarto (`reports/_quarto.yml`), source
  in `reports/`, reading only `data/public/`
  ```bash
  task reports:preview   # local preview
  task reports:render    # build into reports/_site/ (uses reports/_freeze/)
  ```

CI (`static.yml`) deploys both to `https://www.icrc2023.org/surveys/` —
reports at the root, the framework docs under `/titanite/`.

### Notebooks (Marimo)

Analysis notebooks use Marimo (`.py` files), run through the `nb:*` tasks:

```bash
task nb:edit -- notebooks/analysis/q02_gender.py   # Edit
task nb:run -- notebooks/analysis/q02_gender.py    # Run as an app
task nb:export                                      # Export to static HTML
```

- **`notebooks/analysis/`** - Question-specific analysis (`q02_gender`, `q13_gender_ratio`, `10_quick_summary`, `30_comments`, etc.). Target format: Marimo `.py`. Note: the current files are still `.ipynb`; they are converted to `.py` before the `nb:*` tasks can use them.
- **`notebooks/development/`** - Module development (`00_config`, `01_preprocess`, `03_crosstab`, `04_chi2_test`, `06_cluster`, etc.). Target format: Marimo `.py`, the same as `notebooks/analysis/`. These are still `.ipynb` for now.

## Development Workflow

**Basic rule:** make changes on a branch, then open a PR to `main`.
- For a small change, create a branch from `main` (`git switch -c <branch>`).
- For a heavy change (long-running, parallel with other work, or touching many files), use a `git worktree` (see below).

### Git Worktree for Branch Development

This project uses `git worktree` for isolated branch development to avoid conflicts and enable parallel development:

```bash
# Create worktree for feature branch
git worktree add ../worktrees/<directory_name> -b <new-branch-name>
cd ../worktrees/<directory_name>

# Setup and develop
task env:setup         # Set up isolated environment
# ... implement features ...

# Test and format before committing
task test              # Run tests
task format            # Format with ruff
task lint              # Lint with ruff
task pre-commit        # Run pre-commit hooks

# Commit and push
git add <files>
git commit -m "type(scope): message"
git push origin <new-branch-name>

# After PR merge, clean up
cd ../../surveys
git fetch --prune
git pull --ff-only
git worktree remove ../worktrees/<directory_name>
```

### GitHub Issue-Driven Development

```bash
# List and view issues
gh issue list
gh issue view <issue-number>

# Create worktree for issue
git worktree add ../worktrees/<issue-branch-name> -b <issue-branch-name>
cd ../worktrees/<issue-branch-name>

# Develop (same workflow as above)
task env:setup
# ... implement fix/feature ...
task test && task format && task pre-commit

# Create PR referencing the issue (title follows the Conventional Commits type(scope) form)
gh pr create --title "fix(<scope>): <description>" --body "Closes #<issue-number>"

# Clean up after merge (see worktree workflow above)
```

**Development Guidelines:**
- Always reference issue numbers in commit messages and PR descriptions
- Use `Closes #<issue-number>` in PR descriptions to auto-close issues
- Create PRs for all changes, even small fixes
- Run all tests and hooks before creating PR

### Package Updates

Use `update-packages` branch only (GitHub Actions restriction):

```bash
# Create isolated worktree for updates
git worktree add ../worktrees/update-packages -b update-packages
cd ../worktrees/update-packages

# Update and test
task deps:outdated     # Check outdated packages
task deps:update       # Update all dependencies
task test              # Verify tests pass

# Commit and push
git add uv.lock
git commit -m "build(uv.lock): update dependencies"
git push origin update-packages

# Clean up after PR merge
cd ../../surveys
git fetch --prune
git pull --ff-only
git worktree remove ../worktrees/update-packages
```

### Version Management

The project uses semantic versioning with commitizen:

```bash
# Check version
task version

# Release procedure (run in order, each step after the previous succeeds)
task bump:check                       # Preview the next version
task bump:auto                        # Bump (or bump:patch / bump:minor / bump:major)
task docs:release -- X.Y.Z            # Scaffold docs/releases/vX.Y.Z.md, then fill it in
task push:tags                        # Push commits and tags
task gh:release -- X.Y.Z              # Create the GitHub release from the release note

# Version files are automatically updated:
# - pyproject.toml:version
# - titanite/__init__.py:__version__
```

`push:release` (GitLab, from the shared tasks) is not used in this project; use `gh:release`.

## Code Style and Conventions

### DO

- Always respond in **Japanese**, except for code and docstrings.
- Use **English** for all code, comments, and docstrings.
- Output **one function / class at a time**, with explanation.
- Follow **Python (PEP8)** naming conventions (`snake_case` for variables/functions, `PascalCase` for classes)
- Use only predefined modules/functions unless approved.
- Insert `TODO` markers in docstrings when leaving suggestions for improvement.
- Ask when unsure -- never assume functionality or structure.

### DONT

- Do not invent new functions, classes, arguments, or file structures.
- Do not use Japanese in code, comments, docstrings.
- Do not output multiple features or components in one response.
- Do not omit or remove `TODO` or existing discussion points.
- Do not write pseudocode unless explicitly asked.
- Do not change user-established naming, file organization, or conventions.

### Commit Rules

- Use **Conventional Commits** for all Git commit messages.
- Valid types: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, `revert`.
- Use scope where helpful (e.g., `fix(config): handle missing TOML sections`)
- For breaking changes, add `!` after type/scope
- **Do not** include links or email addresses in commit messages (attribution text without links is acceptable)

## Security and Privacy

### Data Handling

**CRITICAL**: Survey responses contain sensitive personal information.

**DO:**
- Keep raw data files locally only (`data/downloaded/`)
- Never commit CSV files to Git (`.gitignore` excludes them)
- Always use `SecureDataHandler` for anonymization
- Review all outputs before publication
- Use cell suppression for n < 5 cases

**DON'T:**
- Upload raw survey data to GitHub/external services
- Include personal information in logs
- Share processed data without privacy review
- Commit intermediate analysis files containing identifiers

**Pre-commit Safeguards:**
- Large files (> 500KB) blocked
- Private keys detected automatically
- Conventional commits enforced

### Testing

```bash
# Run all tests
uv run pytest tests/

# Run specific test category
uv run pytest tests/test_icrc2023_schema.py -v
uv run pytest tests/test_integration_real_world.py -v

# Test coverage
uv run pytest --cov=titanite tests/
```

**Current Coverage:**
- Tests cover all framework components
- Unit tests for schema, processor, security
- Integration tests for real-world scenarios
- Plugin-specific tests for ICRC2023Schema

## Common Gotchas

- Always use `uv run` for command execution to ensure correct Python environment
- Commands typically run from `sandbox/` directory where `config.toml` is located
- Use `task` commands instead of manual workflows for consistency
- `task docs:build` fails with "mkdocstrings plugin is enabled, but mkdocstrings is not installed" if the `docs` group is missing. `uv run` does not install it by default. Run `task deps:setup` first.
- `task pre-commit:setup` writes hooks to the shared `.git/hooks`. Worktrees and the main checkout use the same hooks, so they apply everywhere.
- Pre-commit hooks run automatically - commit may fail until issues are fixed
  - Run `task pre-commit` locally before pushing to catch issues early
- Plugin format is `plugins.package.ClassName` (e.g., `plugins.icrc2023.ICRC2023Schema`)
- DataFrame modifications in SurveyProcessor use `.copy()` to avoid SettingWithCopyWarning
