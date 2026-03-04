# Prompting Toolkit

> A comprehensive prompting ecosystem with real-time enhancement and advanced strategy library

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Python](https://img.shields.io/badge/python-3.9+-brightgreen.svg)](https://www.python.org/)
[![Monorepo](https://img.shields.io/badge/structure-monorepo-purple.svg)](#monorepo-structure)

## 🎥 Explainer Video

[![Watch Explainer Video](assets/infographics/prompting_toolkit_architecture.png)](assets/videos/prompting-toolkit_explainer_pbs.mp4)

*Click image to watch PBS-structured explainer video (2:15) - Problem → Behavior → Solution*

## Installation

```bash
pip install <package-name>
```

For development:
```bash
git clone https://github.com/user/<package-name>.git
cd <package-name>
pip install -e ".[dev]"
```

## Usage

```python
import <package_name>

# Basic usage example
# TODO: Add usage example
```

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Overview

**Prompting Toolkit** is a unified ecosystem that combines two complementary approaches to prompt engineering:

1. **`packages/hook`** - Real-time prompt enhancement for Claude Code users
2. **`packages/framework`** - Advanced prompting strategies for Python developers

Together, they provide end-to-end prompt optimization: from user input to sophisticated multi-strategy execution.

---

## 🎯 Two Packages, One Vision

### `packages/hook` (formerly `prompt-enhancement`)

**User-facing prompt improver** that runs automatically in Claude Code.

- ✨ **Noise Cleaning** - Removes terminal artifacts automatically
- 🎯 **Complexity Analysis** - Categorizes prompts (simple/moderate/complex/expert)
- 🏷️ **Domain Detection** - Identifies context (security, testing, database, frontend)
- 🔀 **Choice UI** - Interactive approval: enhanced vs. original prompt
- 🔒 **Multi-terminal Safe** - Isolated state per terminal session

**Perfect for:** Claude Code users who want automatic prompt improvement without leaving their workflow.

**Installation:** Place in `P:/packages/` or `~/.claude/hooks/_packages/` and enable in settings.

---

### `packages/framework` (formerly `prompting-framework`)

**Developer library** with 23+ prompting strategies and optimization algorithms.

- 🧬 **Meta-Prompt Optimization** - Genetic Algorithm (GA) + Differential Evolution (DE)
- 📚 **Multi-Strategy Support** - Chain-of-Verification, Socratic, Self-Refine, Query Fanout
- 🎛️ **Context-Aware Selection** - Automatic technique selection based on query characteristics
- 📊 **Performance Monitoring** - Built-in tracking and optimization
- 🛡️ **Constitutional Compliance** - Safety constraints built into the framework

**Perfect for:** Python developers building sophisticated AI applications.

**Installation:** `pip install prompting-framework` (after publishing)

---

## 🏗️ Monorepo Structure

```
prompting-toolkit/
├── packages/
│   ├── hook/              # Claude Code integration
│   │   ├── hook/          # Hook modules
│   │   │   ├── prompt_enhancement.py
│   │   │   ├── prompt_choice_state.py
│   │   │   └── __lib_prompt_enhancement/
│   │   └── pyproject.toml
│   │
│   └── framework/         # Python library
│       ├── src/prompting_framework/
│       │   ├── techniques/           # 23+ strategy modules
│       │   ├── meta_prompt_optimizer.py
│       │   ├── prompting_orchestrator.py
│       │   └── context_models.py
│       ├── tests/
│       └── pyproject.toml
│
├── examples/              # Cross-package examples
│   ├── hook_to_framework/  # Using both together
│   └── standalone/         # Individual package usage
│
├── README.md              # This file
├── LICENSE                # MIT
└── OLD_*.md               # Original package docs (preserved)
```

---

## 🚀 Quick Start

### Using `hook` (Automatic Enhancement)

Add to your `P:/.claude/settings.json`:

```json
{
  "env": {
    "PROMPT_ENHANCEMENT_ENABLED": "true",
    "PROMPT_CHOICE_ENABLED": "true"
  }
}
```

Every prompt is now automatically analyzed and enhanced with your choice to accept or decline.

---

### Using `framework` (Python Library)

```python
from prompting_framework import PromptingOrchestrator, PromptingContext

orchestrator = PromptingOrchestrator()
context = PromptingContext(
    query="How should I implement this feature?",
    domain="software",
    complexity="medium"
)

# Auto-select best techniques
techniques = await orchestrator.select_applicable_techniques(context)
print(f"Best techniques: {[t.name for t in techniques]}")

# Or optimize prompts with GA/DE
from prompting_framework import MetaPromptOptimizer

optimizer = MetaPromptOptimizer()
result = optimizer.optimize(
    initial_prompt="You are a helpful assistant.",
    evaluator=lambda prompt: evaluate_quality(prompt)
)
print(f"Optimized: {result.best_prompt}")
```

---

## 💡 Using Both Together

**Example:** Enhanced user prompt → Framework strategy selection

```python
# 1. User types: "implement websocket server"
# 2. hook detects: "security domain, complex"
# 3. hook adds: "Security context: OWASP Top 10 considerations"
# 4. framework selects: Chain-of-Verification + Constitutional Compliance
# 5. Result: Secure-by-design implementation with verification steps
```

See [`examples/hook_to_framework/`](examples/hook_to_framework/) for complete integration examples.

---

## 📊 Portfolio Highlights

**Why this monorepo matters:**

- **Full-stack thinking** - From UX (hook) to library architecture (framework)
- **Real-world integration** - Two packages that work together, not just separate repos
- **Depth + breadth** - Hook shows practical tooling, framework shows algorithmic expertise
- **Monorepo design** - Demonstrates architectural planning and system organization

**Talking points for interviews:**

> "I built a prompting ecosystem that solves two problems:
> 1. **Automatic prompt improvement** for users (via Claude Code hooks)
> 2. **Advanced strategy library** for developers (23+ techniques with GA/DE optimization)
>
> The monorepo structure shows how to organize complementary functionality while keeping packages independently usable. Both packages share testing infrastructure and documentation standards, but can be published separately."

---

## 🧪 Testing

```bash
# Test hook package
cd packages/hook
pytest

# Test framework package
cd packages/framework
pytest --cov=prompting_framework --cov-report=html

# Test all packages from root
pytest
```

---

## 📦 Installation

### Option A: Local Development (Monorepo)

```bash
git clone https://github.com/csf-dev/prompting-toolkit.git
cd prompting-toolkit

# Install both packages in editable mode
pip install -e packages/hook
pip install -e packages/framework
```

### Option B: Individual Packages

```bash
# Just the hook (Claude Code integration)
cp -r packages/hook ~/.claude/hooks/_packages/prompt-hook

# Just the framework (Python library)
pip install prompting-framework  # After publishing to PyPI
```

---

## 🛠️ Development

### Code Quality

```bash
# Format
black packages/

# Lint
ruff check packages/

# Type check
mypy packages/framework/src/
```

### Pre-commit Hooks

```bash
# Install (from package root)
pip install pre-commit
pre-commit install
```

---

## 📝 Migration from Original Packages

**If you were using:**

- `prompt-enhancement` → Now `packages/hook`
- `prompting-framework` → Now `packages/framework`

**All functionality is preserved.** Update your imports:

```python
# Old
from prompt_enhancement.hook import prompt_enhancement

# New (hook package)
from prompt_hook.hook import prompt_enhancement

# Old
from prompting_framework import PromptingOrchestrator

# New (framework package - same!)
from prompting_framework import PromptingOrchestrator
```

---

## 🤝 Contributing

Contributions welcome! Please see:
- `packages/hook/CONTRIBUTING.md` - Hook-specific guidelines
- `packages/framework/CONTRIBUTING.md` - Framework-specific guidelines

---

## 📄 License

MIT License - see [LICENSE](LICENSE)

---

## 🗺️ Roadmap

- [ ] PyPI publishing for `prompting-framework`
- [ ] VS Code extension for `hook` functionality
- [ ] Additional techniques in framework (target: 30+)
- [ ] Performance benchmarks and comparison charts
- [ ] Integration tests covering both packages

---

## 📚 Original Documentation

Preserved for reference:
- [OLD_PROMPT_ENHANCEMENT_README.md](OLD_PROMPT_ENHANCEMENT_README.md) - Original `prompt-enhancement` docs
- [OLD_PROMPTING_FRAMEWORK_README.md](OLD_PROMPTING_FRAMEWORK_README.md) - Original `prompting-framework` docs

---

## 🌟 Acknowledgments

Built with:
- [Python](https://www.python.org/) - Language and ecosystem
- [Claude Code](https://claude.ai/code) - Hook integration platform
- [DEAP](https://github.com/DEAP/deap) - Optimization algorithm inspiration
- [pytest](https://pytest.org/) - Testing framework

---

**Author:** [Your Name] | **GitHub:** [@csf-dev](https://github.com/csf-dev)
