# daliclgx

## Development Environment Setup

### Prerequisites

- [Git](https://git-scm.com/) (v2.30+)
- [Python 3](https://www.python.org/) (for pre-commit hooks)
- A code editor — [VS Code](https://code.visualstudio.com/) is recommended

### Getting Started

1. **Clone the repository**

   ```bash
   git clone https://github.com/Floorcliincrease/daliclgx.git
   cd daliclgx
   ```

2. **Install pre-commit hooks**

   ```bash
   pip install pre-commit
   pre-commit install
   ```

   This sets up Git hooks that automatically check for common issues (trailing whitespace, merge conflicts, large files, etc.) before each commit.

3. **Open in VS Code** (recommended)

   ```bash
   code .
   ```

   VS Code will prompt you to install recommended extensions. Accept to get the best development experience.

### Project Structure

```
.
├── .editorconfig              # Editor formatting rules
├── .gitattributes             # Git line-ending normalization
├── .gitignore                 # Ignored files and directories
├── .pre-commit-config.yaml    # Pre-commit hook configuration
├── .vscode/
│   ├── extensions.json        # Recommended VS Code extensions
│   └── settings.json          # VS Code workspace settings
└── README.md
```

### Editor Configuration

This project uses [EditorConfig](https://editorconfig.org/) to maintain consistent coding styles across different editors. Most modern editors support EditorConfig natively or via a plugin.

Key settings:
- **Indent**: 2 spaces (4 for Python)
- **Line endings**: LF
- **Charset**: UTF-8
- **Trailing whitespace**: trimmed (except in Markdown)
- **Final newline**: inserted

### Pre-commit Hooks

The following checks run automatically on each commit:

| Hook | Description |
|------|-------------|
| `trailing-whitespace` | Removes trailing whitespace |
| `end-of-file-fixer` | Ensures files end with a newline |
| `check-yaml` | Validates YAML syntax |
| `check-json` | Validates JSON syntax |
| `check-added-large-files` | Prevents files >500KB from being committed |
| `check-merge-conflict` | Detects leftover merge conflict markers |
| `detect-private-key` | Prevents committing private keys |
| `mixed-line-ending` | Normalizes line endings to LF |

To run all hooks manually:

```bash
pre-commit run --all-files
```
