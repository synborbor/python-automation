# python-automation

![CI](https://github.com/synborbor/python-automation/actions/workflows/ci.yml/badge.svg) ![License](https://img.shields.io/github/license/synborbor/python-automation) ![Version](https://img.shields.io/github/v/release/synborbor/python-automation)

Modular Python automation toolkit with CLI, Pydantic config, pytest, CI/CD for API integrations

## Features
- Modular CLI structure with Click/Typer
- Pydantic-based configuration management
- Comprehensive test suite with pytest
- Type-safe code with mypy
- Automated PyPI publishing

## Tech Stack
`Python` `Click/Typer` `Pydantic` `pytest` `mypy`

## Quick Start
```bash
# Clone the repository
git clone https://github.com/${owner}/${repo}.git
cd ${repo}

# Create virtual environment
python -m venv .venv
source .venv/bin/activate

# Install dependencies
pip install -e .[dev]

# Run CLI
python -m src.cli --help
```

## Project Structure
```
Python Automation Scripts/
├── src/                 # Source code
│   ├── cli.py           # CLI entry point
│   ├── config.py        # Configuration
│   └── utils.py         # Utilities
├── tests/               # Test suite
├── docs/                # Documentation
├── .github/workflows/   # CI/CD pipelines
├── scripts/             # Utility scripts
└── config/              # Config files
```

## Contributing
See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## License
MIT

---

*Generated with [GitHub Repo Factory](https://github.com/your-org/github-repo-factory)*
