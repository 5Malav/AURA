# AURA — Notes

## v0.1 — Project Setup

**Goal:** an empty but properly organised project — safe API key, clean structure, on GitHub, tagged `v0.1`.

---

### Step 1 — Planned the project structure
Decided where each type of file will live before writing any code.

| Folder / File | Purpose |
|---|---|
| `src/` | Application code |
| `src/tools/` | Agent tools (search, calculator) |
| `src/config.py` | Settings |
| `prompts/` | Prompts sent to the LLM |
| `tests/` | Automated tests |
| `evals/` | Evaluation dataset and reports |
| `logs/` | Run logs |
| `notes/` | Learning notes |
| `.env` | API key (secret) |
| `README.md` | Project guide |
| `CHANGELOG.md` | Changes per version |

Rule: create a folder only when it is needed.

**Interview angle:** A clear structure means we find problems fast during an incident, secrets stay in one known place, and anyone can understand the repo quickly.

---

### Step 2 — Created the GitHub repository
Created the repo `AURA` on github.com.

---

### Step 3 — Cloned the repo to our Mac
```
cd ~
git clone https://github.com/5Malav/aura.git
cd aura
```
- `cd ~` — go to the home folder
- `git clone` — download the repo, already connected to GitHub
- `cd aura` — move into the project folder

---

### Step 4 — Created the project skeleton
```
mkdir src notes
touch src/config.py notes/notes.md CHANGELOG.md .gitignore
ls
```
- `mkdir` — create folders
- `touch` — create empty files
- `ls` — list the contents to verify

---

### Step 5 — Added .gitignore
Lists files Git must never upload:
```
.env
.venv/
logs/
__pycache__/
.DS_Store
```
| Entry | Why it is ignored |
|---|---|
| `.env` | Our secret API key |
| `.venv/` | Our private Python — large and specific to our Mac |
| `logs/` | Run records — may contain private data |
| `__pycache__/` | Temporary files Python creates |
| `.DS_Store` | Mac system junk files |

Done before the first commit, because a committed secret stays in Git history permanently.

**Interview angle:** "How do you keep secrets out of Git?" → Add them to `.gitignore` before the first commit, keep them in `.env`, and verify with `git check-ignore`.

---

### Step 6 — First commit and push
```
git add .
git status
git commit -m "v0.1: project skeleton"
git push
```
- `git add .` — stage all changes
- `git status` — review what will be saved
- `git commit` — save a snapshot with a message
- `git push` — upload to GitHub

---

### Step 7 — Fixed the remote URL
```
git remote set-url origin https://github.com/5Malav/AURA.git
git remote -v
```
The repo is named `AURA` (uppercase). Pointed Git to the correct address instead of relying on GitHub's redirect.

---

### Step 8 — Created the virtual environment
```
python3 --version
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
which python
```
- `python3 --version` — confirmed Python 3.11.9 (3.10+ required)
- `python3 -m venv .venv` — created a private Python for AURA in `.venv/`
- `source .venv/bin/activate` — turned it on; prompt shows `(.venv)`
- `pip install --upgrade pip` — updated the package installer inside `.venv`
- `which python` — confirmed the active Python is the one in `.venv`

Why: each project keeps its own packages, so projects never break each other.

Rules:
- Run `source .venv/bin/activate` in every new terminal. `deactivate` turns it off.
- `.venv/` is in `.gitignore`, so it is never uploaded.
- `.python-version` (created by pyenv) records our Python version and is committed.

**Interview angle:** "Why use virtual environments?" → Each project gets isolated dependencies, so a version change in one project cannot break another.

---

### Step 9 — .env and .env.example
1. Created a separate API key named `aura-dev` in the Anthropic console.
2. Created `.env` in the project root:
   ```
   ANTHROPIC_API_KEY=sk-ant-...
   ```
3. Created `.env.example` with a fake value:
   ```
   ANTHROPIC_API_KEY=your-key-here
   ```
4. Verified protection:
   ```
   git check-ignore .env
   git status
   ```
   - `git check-ignore .env` printed `.env` → Git is ignoring it.
   - `git status` showed `.env.example` but not `.env`.
5. Committed only the template:
   ```
   git add .env.example
   git commit -m "add .env.example template"
   git push
   ```

| File | Contains | Uploaded? |
|---|---|---|
| `.env` | Real API key | Never |
| `.env.example` | Fake value | Yes — tells others which keys are needed |

Why a separate key per project: if it leaks, we revoke only that key and other projects keep working.

---

### Step 10 — config.py (settings + API key check)

**Purpose:** one file that loads all settings. The rest of AURA imports from here and never reads `.env` directly.

**Install**
```
pip install python-dotenv
pip freeze > requirements.txt
```
- `python-dotenv` — library that reads the `.env` file.
- `pip freeze > requirements.txt` — saves the exact packages and versions we use, so anyone can install the same ones with `pip install -r requirements.txt`.

**Code — `src/config.py`**
```python
1   """AURA configuration: all settings load from one place."""
2   import os
3
4   from dotenv import load_dotenv
5
6   load_dotenv()
7
8   ANTHROPIC_API_KEY = os.getenv("ANTHROPIC_API_KEY")
9
10  if not ANTHROPIC_API_KEY:
11      raise RuntimeError("ANTHROPIC_API_KEY is missing. Add it to the .env file.")
```

**Line by line**
| Line | Code | Simple meaning |
|---|---|---|
| 1 | `"""AURA configuration..."""` | A docstring — a short label saying what this file is for. |
| 2 | `import os` | Brings in Python's built-in `os` toolbox, which can read environment variables. |
| 4 | `from dotenv import load_dotenv` | Brings in one tool, `load_dotenv`, from the library we installed. |
| 6 | `load_dotenv()` | Opens `.env` and loads its values so Python can see them. |
| 8 | `ANTHROPIC_API_KEY = os.getenv("ANTHROPIC_API_KEY")` | Reads the key's value and stores it under a name. If the key is not there, the value is `None`. |
| 10 | `if not ANTHROPIC_API_KEY:` | Checks: is the key missing or empty? |
| 11 | `raise RuntimeError(...)` | If missing, stop AURA immediately with a clear message. |

**What happens when AURA starts (in order)**
1. Python runs `config.py`.
2. `load_dotenv()` reads `.env`.
3. `os.getenv()` picks out the API key.
4. Key found → AURA continues silently.
5. Key missing → AURA stops with: `RuntimeError: ANTHROPIC_API_KEY is missing. Add it to the .env file.`

**Two functions, two jobs**
| Function | Comes from | Job |
|---|---|---|
| `load_dotenv()` | `dotenv` library | Loads the whole `.env` file |
| `os.getenv("NAME")` | Python's `os` | Reads one value |

**Testing both paths**
| Test | Command | Result |
|---|---|---|
| Key present | `python src/config.py` | No output (success) |
| Key missing | `mv .env .env.bak` → `python src/config.py` → `mv .env.bak .env` | `RuntimeError` shown |

We test the failure path on purpose, to prove the safety check really works.

**Commit**
```
git add src/config.py requirements.txt .python-version
git commit -m "add config with fail-fast API key check"
git push
```

**Rules**
- Never `print` the API key. Printed keys end up in terminal history and logs.
- Secrets live only in `.env`, never in code.

**Interview angle**
- "How do you manage secrets in a Python app?" → Keep them in environment variables loaded from a gitignored `.env` file, read them in one config module, and commit only an `.env.example` template.
- "What is fail-fast?" → Check critical requirements at startup and stop immediately with a clear error, instead of failing halfway through a task. Like a pre-flight checklist: find the problem on the ground, not in the air.

---

### Step 11 — Release v0.1
1. Wrote `README.md` — description, setup steps, structure, evaluation status, roadmap.
2. Added the v0.1 entry to `CHANGELOG.md`.
3. Updated `notes/notes.md`.
4. Committed, tagged and pushed:
   ```
   git add README.md CHANGELOG.md notes/notes.md
   git commit -m "release v0.1: README, CHANGELOG, notes"
   git push
   git tag -a v0.1 -m "v0.1: project setup"
   git push origin v0.1
   ```
- `git tag -a v0.1` — a permanent label on this exact snapshot, so we can always return to it.
- `git push origin v0.1` — uploads the tag. Tags are not uploaded by a normal `git push`.

---

### Final structure (v0.1)
```
aura/
├── .venv/              (ignored — never uploaded)
├── .env                (ignored — never uploaded)
├── .env.example
├── .gitignore
├── .python-version
├── CHANGELOG.md
├── README.md
├── requirements.txt
├── notes/notes.md
└── src/config.py
```

---

### Mistakes and fixes
| Mistake | Fix | Lesson |
|---|---|---|
| Skipped the command that creates README/CHANGELOG | Re-ran `touch` | Verify with `ls` after commands |
| Ran `git clone` inside `aura`, creating `aura/aura/` | Deleted folder, cloned fresh from home | Check the current folder before running commands — the prompt shows it |
| "Repository moved" warning on push | `git remote set-url` | Use the exact address, not redirects |
| Wrote `os.load_dotenv()` | Changed to `os.getenv()` | `load_dotenv` loads the file; `os.getenv` reads one value. Read tracebacks bottom-up: error type first, then file and line. |

---

### Open items
- [ ] Check why the home folder showed as a Git repo (`main*`, 10K changes) in VS Code

---

### Takeaway
Reliability starts before the first line of agent code. A clear structure, secrets kept out of Git, and a fail-fast config check prevent the most common early failures: lost time during incidents, leaked keys, and crashes halfway through a task.