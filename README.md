# CSC172 – Data Mining: Setup Guide

How to set up and run `Model_Cuajotor_ZjannHenry.ipynb`.

## Requirements

- Python 3.11 or newer (tested on 3.13)
- VS Code with the **Python** and **Jupyter** extensions
- About 4 GB of free disk space (PyTorch is large)

## Folder layout

The notebook expects the data file in a `data` folder next to it:

```
csc172/
├── data/
│   └── GamingStudy_data.csv
├── Model_Cuajotor_ZjannHenry.ipynb
├── Model_Cuajotor_ZjannHenry.html
├── requirements_model.txt
└── .gitignore
```

If your CSV is somewhere else, change `DATA_PATH` near the top of the notebook.

## 1. Clone the repository

```bash
git clone https://github.com/Sacchanoru/csc172.git
cd csc172
```

## 2. Create and activate a virtual environment

**Windows (PowerShell)**
```powershell
python -m venv .venv
.venv\Scripts\activate
```

If PowerShell says running scripts is disabled, run this once and try again:
```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```

**macOS / Linux**
```bash
python3 -m venv .venv
source .venv/bin/activate
```

You should see `(.venv)` at the start of the terminal line.

## 3. Install the packages

```bash
pip install -r requirements_model.txt
```

## 4. Run the notebook

1. Open `Model_Cuajotor_ZjannHenry.ipynb` in VS Code.
2. Click **Select Kernel** (top right) → **Python Environments** → `.venv`.
3. Click **Restart**, then **Run All**.

Without TabPFN, a full run takes about 5 minutes on a CPU. If TabPFN is not set up, the notebook prints a message and skips it; everything else still runs.

## 5. Optional: set up TabPFN

TabPFN needs a free, one-time license acceptance before it can download its model.

1. Go to [ux.priorlabs.ai](https://ux.priorlabs.ai) and register. Every field on the profile form is required (including **Surname**), or the Continue button does nothing.
2. Open **Licenses** and accept the **TabPFN-3.5** license.
3. Open **API Keys**, click **Create Key**, and copy it.
4. Save the key as an environment variable. **Never paste it into the notebook.**

   **Windows (PowerShell)**
   ```powershell
   setx TABPFN_TOKEN "your-key"
   $env:TABPFN_TOKEN = "your-key"
   ```
   **macOS / Linux** (add to `~/.bashrc` or `~/.zshrc` to keep it)
   ```bash
   export TABPFN_TOKEN="your-key"
   ```
5. Test it (downloads the model, about 876 MB, the first time):
   ```bash
   python -c "import numpy as np; from tabpfn import TabPFNClassifier; TabPFNClassifier().fit(np.random.rand(20,3), np.arange(20)%2); print('TabPFN ready')"
   ```
6. **Close and reopen VS Code** so the notebook sees the key, then Restart → Run All.

> On Windows, TabPFN's browser login can crash with `OSError: [WinError 10038]`. Use the API-key method above instead.

## 6. Optional: use an NVIDIA GPU

`pip` installs a CPU-only PyTorch on Windows, so TabPFN runs slowly and only uses a 3,000-row sample per fit. To use an NVIDIA GPU:

1. Pick **Stable → your OS → Pip → Python → CUDA** at [pytorch.org/get-started/locally](https://pytorch.org/get-started/locally/) and copy the command.
2. In the activated environment, run:
   ```bash
   pip uninstall torch -y
   pip install torch --index-url https://download.pytorch.org/whl/cu128
   ```
   (Use the exact command pytorch.org gives you.)
3. Check it:
   ```bash
   python -c "import torch; print(torch.cuda.is_available(), torch.cuda.get_device_name(0))"
   ```
   You should see `True` and your GPU's name. If you see `False`, update your NVIDIA driver and restart.

The notebook's TabPFN settings cell should now print `GPU: True`. On an RTX 4050 laptop GPU, each TabPFN fold takes about 3 minutes.

## TabPFN settings

These are at the top of the notebook:

| Setting | Default | What it does |
|---|---|---|
| `USE_TABPFN` | `True` | Set to `False` to skip TabPFN entirely |
| `TABPFN_MAX_TRAIN_CPU` | `3000` | Training rows per fit on a CPU |
| `TABPFN_MAX_TRAIN_GPU` | `None` (all rows) | Training rows per fit on a GPU; try `5000` if it is slow or runs out of memory |
| `TABPFN_N_ESTIMATORS` | `4` | Ensemble size; lower is faster |

## Troubleshooting

| Problem | Fix |
|---|---|
| `FileNotFoundError` for the CSV | Put `GamingStudy_data.csv` in `data/`, or change `DATA_PATH` |
| `ModuleNotFoundError` | The kernel is not `.venv`; reselect it, or rerun `pip install -r requirements_model.txt` |
| "TabPFN could not run…" | The API key is missing or VS Code was not restarted after `setx` |
| `ModuleNotFoundError: No module named 'torch'` after a GPU install | Close the notebook, delete the leftover `~orch` folder in `.venv\Lib\site-packages`, then rerun the `pip install torch …` command |
| `CUDA out of memory` | Set `TABPFN_MAX_TRAIN_GPU = 5000` |
