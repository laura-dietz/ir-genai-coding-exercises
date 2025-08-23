# Information Retrieval and Generation Systems

Programming Homework (Templates)

Replace this line with your name. 


Here’s a clean and polished version of your installation guide with:

* Consistent formatting (headings, indentation)
* Numbered steps
* Clear separation of alternatives
* Minor spelling and grammar fixes
* Inline code formatting

---

# Installation

## 1. Install Python and create a virtual environment

Choose one of the following options:

### Option A: Using pyenv (recommended if available)

```bash
pyenv install 3.12.3
pyenv virtualenv 3.12.3 irg-env
pyenv activate irg-env
````

### Option B: Using built-in Python `venv` (no pyenv required)


```bash
python3 -m venv irg-env
source irg-env/bin/activate 
```

On Windows:
```bash
python3 -m venv irg-env
irg-env\Scripts\activate
  ```

---

## 2. Install dependencies

```bash
pip install -r requirements.txt
```

Alternatively, if you have [`uv`](https://github.com/astral-sh/uv) installed: `
uv pip install -r requirements.txt`

---

## 3. Check the installation

To verify that your environment is set up correctly, run:

```bash
python setupcheck.py
```

---

# Activation

You only need to perform the installation once. However, **every time you sit down to work on the project**, you need to activate your Python environment.

Use the appropriate command depending on how you created your environment:

* **Option A (pyenv):**

  ```bash
  pyenv activate irg-env
  ```

* **Option B (venv):**

  ```bash
  source irg-env/bin/activate      # On Windows: irg-env\Scripts\activate
  ```

  On Windows:
  ```bash
  irg-env\Scripts\activate
  ```

After activation, you can run any Python script or module as usual.

You can verify that the correct environment is active by running:

```bash
python setupcheck.py
```

---

# Managing Dependencies

If you want to add more Python packages, simply add them to `requirements.txt`.

If you're comfortable with modern Python packaging, you can optionally switch to using a `pyproject.toml` instead.


# Homework

Please see the `README.md` file in the respective homework folders.

* `./prog1`: Simple Retrieval System


Necessary datasets are in the folder `./data/`