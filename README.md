# Airbnb Listing Classification and Property Segmentation

A machine learning project on **Inside Airbnb London** data (91,954 listings, scraped September 2026). It answers three research questions:

- **RQ1:** Can listing characteristics predict a property's **room type**? (Decision Tree Classifier)
- **RQ2:** Can **K-Means Clustering** find meaningful groups of listings?
- **RQ3:** What makes those groups different, and how is that useful for accommodation market analysis?

**Team:** Navin Lamsal (data and EDA) · Dhiraj Gyawali (Decision Tree) · Sanju Khadka (K-Means and comparison)

---

## 1. Download the dataset

The raw CSV is too large for GitHub, so it is shared on OneDrive:

**Download link:**
(https://yorksj-my.sharepoint.com/:x:/g/personal/navin_lamsal_yorksj_ac_uk/IQCVi-L36FXLRqoABa6zz64wAVEPaCaqvAk4x1OPKYddNUA?e=2StpgP)

1. Open the link and click **Download**.
2. Make sure the file is named exactly **`insideairbnb.csv`**. Rename it if needed.
3. Put it in the `data/raw/` folder of this project:

```
Activity1/
└── data/
    └── raw/
        └── insideairbnb.csv   <-- put the downloaded file here
```

Create the `data/raw/` folder if it does not exist. The notebook reads the file from exactly this path, so it will not find the file anywhere else.

---

## 2. Install Python and the libraries

You need **Python 3.10 or newer**. Check your version:

```bash
python --version
```

### Option A: virtual environment (recommended)

Open a terminal **inside the project folder** and run:

**Windows (PowerShell)**
```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirement.txt
pip install jupyter
```

**macOS / Linux**
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirement.txt
pip install jupyter
```

> If PowerShell says running scripts is disabled, run `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` once, then try again.

### Option B: Anaconda

If you already use Anaconda, you can skip the virtual environment and run this in the project folder:

```bash
pip install -r requirement.txt
```

### Libraries used

| Library | Used for |
|---|---|
| pandas, numpy | loading and cleaning the data |
| matplotlib, seaborn | charts |
| scikit-learn | Decision Tree, K-Means, scaling, evaluation metrics |
| joblib | saving and loading trained models (installed with scikit-learn) |
| jupyter | running the notebook (installed separately, see above) |

---

## 3. Run the notebook

From the project folder (with the environment activated):

```bash
jupyter notebook
```

Then open **`notebook.ipynb`** and click **Run → Run All Cells** (or **Kernel → Restart & Run All**).

**Using VS Code instead:** open the project folder, open `notebook.ipynb`, click **Select Kernel** (top right), choose the `.venv` (or Anaconda) Python, then click **Run All**.

> **Important:** start Jupyter or VS Code **from the project folder**. The notebook uses relative paths such as `data/raw/insideairbnb.csv`. If it is started from another folder, you will get a `FileNotFoundError`.

A full run takes about **1–2 minutes**. The elbow and silhouette cells are the slowest (about 30 seconds together).

---

## 4. What the notebook produces

Running the notebook creates or overwrites these files:

| Output | Location |
|---|---|
| Cleaned dataset (57,753 rows × 22 columns) | `data/processed/cleaned_dataset.csv` |
| Trained Decision Tree + its encoder | `models/decision_tree_model.pkl`, `models/encoder.pkl` |
| Trained K-Means + its scaler | `models/kmeans_model.pkl`, `models/scaler.pkl` |
| All charts (PNG) | `outputs/` |

All results are reproducible because the notebook uses a fixed random seed (`RANDOM_STATE = 42`). You should get the same numbers we did: about **89.9 % test accuracy** for the Decision Tree and **4 clusters** with a silhouette score of about **0.200**.

---

## 5. Project files

| File / folder | Description |
|---|---|
| `notebook.ipynb` | The main notebook: cleaning, EDA, Decision Tree, K-Means |
| `requirement.txt` | Python libraries needed |
| `data/raw/` | Raw dataset (download from OneDrive, see step 1) |
| `data/processed/` | Cleaned dataset created by the notebook |
| `models/` | Saved trained models |
| `outputs/` | Saved charts |

---

## 6. Common problems

| Problem | Fix |
|---|---|
| `FileNotFoundError: data/raw/insideairbnb.csv` | The CSV is missing, has a different name, or Jupyter was started from another folder. See steps 1 and 3. |
| `ModuleNotFoundError: No module named 'sklearn'` (or pandas, seaborn …) | The notebook kernel is not the environment where you installed the libraries. Select the right kernel, or run `pip install -r requirement.txt` again in that environment. |
| `TypeError` about `sparse_output` in `OneHotEncoder` | Your scikit-learn is too old. Run `pip install -U scikit-learn` (version 1.4 or newer is needed). |
| The OneDrive file downloads as a `.zip` | Extract it and place `insideairbnb.csv` in `data/raw/`. |
| Charts do not appear | Make sure you are running the notebook in Jupyter or VS Code, not as a plain `.py` script. |

---

## Data source and privacy

Data: [Inside Airbnb](https://insideairbnb.com/get-the-data/) – London listings. The cleaned dataset deliberately excludes personal host information (names, photos, profile text) in line with UK GDPR data minimisation.
