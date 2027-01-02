# python-template

A starter layout for small Python projects. Click **Use this template** on GitHub to begin a new project with the same structure.

## Setup

### Cloning the repo
https:
```
git clone https://github.com/your-github-account/repo-name.git
```
ssh:
```
git clone git@github.com:your-github-account/repo-name.git
```

Windows (PowerShell):

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

macOS or Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Run the tests

```bash
pytest
```

You should see `1 passed`.

## Folder layout

```text
python-template/
├── src/
│   └── template/
│       ├── __init__.py
│       └── maths.py       # example function
├── tests/
│   └── test_maths.py      # example test
├── pytest.ini             # tells pytest where to find src/
├── requirements.txt       # pinned packages
├── .gitignore
└── README.md
```

## Starting a new project from this template

1. Click **Use this template** on GitHub and name the new repo.
2. Rename `src/template/` to your project's name.
3. Update the import in `tests/` to match the new name.
4. Replace this README with your own: what it does, how to set it up, how to run it.
