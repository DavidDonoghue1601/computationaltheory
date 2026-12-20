# Computational Theory Assessment - SHA-256

This is my repository for the Computational Theory module at ATU (Winter 26/27). The aim was to build the SHA-256 hash function in Python from scratch, using the [Secure Hash Standard](https://doi.org/10.6028/NIST.FIPS.180-4), and then check that my version gives the same answers as Python's own `hashlib`. It's broken into six problems, starting with how to represent the data and ending with the full hash function. 

## What's in the repo

- `problems.ipynb` - the main notebook with all six problems
- `requirements.txt` - the packages you need to run it
- `AGENTS.md` - the AI instructions file the assessment asked for
- `.gitignore` - tells Git which files to leave out

## Jupyter notebooks

If you haven't used one before, a [Jupyter notebook](https://jupyter.org/) is a document with text and code mixed together in cells. You run the cells in order and the output shows up under each one. The quickest way is to click Run All.

## Running the notebook

I tested it on Python 3.13.15 with NumPy 2.5.3. It only needs NumPy and takes a few seconds to run. There are three ways to run it - pick whichever suits you.

### Option 1: Google Colab (easiest, nothing to install)

1. Open the notebook in [Google Colab](https://colab.research.google.com/github/DavidDonoghue1601/computationaltheory/blob/main/problems.ipynb). You'll need to be signed in to a Google account.
2. Go to **Runtime > Run all**.
3. If Colab warns that the notebook wasn't written by Google, click **Run anyway**.

### Option 2: On your own machine

1. Install [Python 3](https://www.python.org/downloads/) and [Git](https://git-scm.com/downloads). On Windows, tick **"Add python.exe to PATH"** when installing Python.

2. Open a terminal (PowerShell on Windows, Terminal on Mac) and download the repo:

   ```bash
   git clone https://github.com/DavidDonoghue1601/computationaltheory.git
   cd computationaltheory
   ```

3. Create and activate a virtual environment, which keeps the packages for this project separate from everything else:

   Windows:
   ```powershell
   python -m venv .venv
   .venv\Scripts\activate
   ```

   Mac/Linux:
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```

   You'll see `(.venv)` at the start of the line when it's active.

4. Install the packages:

   ```bash
   pip install -r requirements.txt
   ```

5. Open the notebook:

   ```bash
   jupyter notebook problems.ipynb
   ```

   It opens in your browser. Go to **Run > Run All Cells**.

### Option 3: VS Code

This is what I used.

1. Install [VS Code](https://code.visualstudio.com/), then install the **Python** and **Jupyter** extensions (both by Microsoft) from the Extensions tab on the left.
2. Download the repo (step 2 of Option 2 above), then go to **File > Open Folder** and open the `computationaltheory` folder.
3. Open `problems.ipynb` and click **Select Kernel** in the top right.
4. Choose **Python Environments**, then:
   - if you already made a `.venv` in Option 2, pick it, or
   - choose **Create Python Environment > Venv**, pick your Python, and tick `requirements.txt` so the packages install automatically.
5. Click **Run All** at the top of the notebook.

### Troubleshooting

- **`python` is not recognised (Windows):** try `py` instead of `python`, or reinstall Python with "Add python.exe to PATH" ticked.
- **`.venv\Scripts\activate` is blocked (Windows):** run `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` in PowerShell, choose `Y`, then try again.
- **`ModuleNotFoundError: No module named 'numpy'`:** the packages aren't installed in the environment the notebook is using. Make sure `(.venv)` is active and run `pip install -r requirements.txt` again, or in VS Code check that the `.venv` kernel is selected.

## Notes

- My version is a lot slower than `hashlib`, since `hashlib` is written in C. It's meant for learning how SHA-256 works, not for real use.
- I listed all my problems in the [Issues](https://github.com/DavidDonoghue1601/computationaltheory/issues) tab, with one issue per problem.

## Use of AI

I used Claude (Anthropic) throughout this project. It helped me understand the brief and the standard. I also used it to find resources and links to tools and websites that I used to solve the various problems. These websites are all listed in the references section of each problem / sub problem.