# Customer Churn Prediction (Project Scaffold)

A Python directory-scaffolding utility (`CreateStructure.py`) that generates a folder and file layout from `folders.txt` for a Telco Customer Churn Prediction project.

**Status:** Scaffold / Placeholder (only `CreateStructure.py` and `folders.txt` contain implementation; generated project files are empty placeholders)

## Key Capabilities

- **Tree-to-Directory Generator** (`CreateStructure.py`): Parses ASCII tree notation (`├──`, `└──`, `│`) from `folders.txt` and creates the corresponding directory and placeholder file structure under `generated_project/`.

## Architecture

```mermaid
flowchart LR
    Tree["folders.txt"] --> Script["CreateStructure.py"]
    Script --> Out["generated_project/ (scaffolded files)"]
```

## Quick Start

```bash
python CreateStructure.py
```

## Tech Stack
- Python 3 (`os` standard library).

## License
No license file is currently present in this repository.